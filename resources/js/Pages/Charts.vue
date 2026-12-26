<script setup lang="ts">
import AuthenticatedLayout from "@/Layouts/AuthenticatedLayout.vue";
import { Head, router } from "@inertiajs/vue3";
import { ref, shallowRef, onMounted, onUnmounted, watch, computed } from "vue";
import { Chart, registerables } from "chart.js";
import Modal from "@/Components/Modal.vue";
import type { DailyStat } from "@/Types/dailystat";

Chart.register(...registerables);

interface AvailableMonth {
    value: string;
    label: string;
}

const props = defineProps<{
    dailyStats: DailyStat[];
    filters: {
        start_month: string;
        end_month: string;
    };
    availableMonths: AvailableMonth[];
}>();

const chartCanvasRef = ref<HTMLCanvasElement | null>(null);
let chartInstance: Chart | null = null;

const startMonthFilter = ref(props.filters.start_month);
const endMonthFilter = ref(props.filters.end_month);

// Track visualization visibility states independently across variables
const visibilitySettings = ref({
    weight: true,
    bodyFat: true,
    sleep: false,
    mood: false,
    workout: false,
    cardio: false,
    alcohol: false,
    notes: true,
});

const windowWidth = ref(window.innerWidth);
function handleResize() { windowWidth.value = window.innerWidth; }
const isMobile = computed(() => windowWidth.value < 640);

// Chronologically sorted records ensuring line charts read oldest to newest
const sortedDailyStats = computed(() => {
    return [...props.dailyStats].sort((a, b) => {
        if (!a.log_date || !b.log_date) return 0;
        return new Date(a.log_date).getTime() - new Date(b.log_date).getTime();
    });
});

// Number of logs in the selected period that hold a value for each metric.
// Weight, body fat and sleep are stored as 0 when left empty, so 0 is not counted.
const recordCounts = computed(() => {
    const countLogs = (hasValue: (stat: DailyStat) => unknown) =>
        props.dailyStats.filter(hasValue).length;

    return {
        weight: countLogs((s) => s.body_weight),
        bodyFat: countLogs((s) => s.body_fat),
        sleep: countLogs((s) => s.sleep_duration),
        mood: countLogs((s) => s.mood),
        workout: countLogs((s) => s.workout),
        cardio: countLogs((s) => s.cardio),
        alcohol: countLogs((s) => s.alcohol),
        notes: countLogs((s) => s.notes?.trim()),
    };
});

// Chronological target labels mapped from sorted telemetry records
const chartLabels = computed(() => {
    return sortedDailyStats.value.map((stat) => {
        if (!stat.log_date) return "";
        const date = new Date(stat.log_date);
        return date.toLocaleDateString("en-US", {
            month: "short",
            day: "numeric",
            ...(isMobile.value ? {} : { year: "2-digit" }),
            timeZone: "UTC",
        });
    });
});

const metricColors = {
    weight: "rgb(249, 115, 22)",
    bodyFat: "rgb(236, 72, 153)",
    sleep: "rgb(59, 130, 246)",
    mood: "rgb(34, 197, 94)",
    workout: "rgb(168, 85, 247)",
    cardio: "rgb(6, 182, 212)",
    alcohol: "rgb(239, 68, 68)",
};

// Pixel positions reported by the chart, used to place the note icons and the hover box
interface ChartLayout {
    width: number;
    left: number;
    right: number;
    top: number;
    bottom: number;
    dayPositions: number[];
}

const NOTE_ROW_HEIGHT = 24;
const HOVER_BOX_WIDTH = 256;
const HOVER_BOX_GAP = 12;
const NOTE_PREVIEW_LENGTH = 200;
const NOTE_PREVIEW_LINES = 5;

const chartWrapperRef = ref<HTMLElement | null>(null);
const chartLayout = shallowRef<ChartLayout | null>(null);
const activeIndex = ref<number | null>(null);
const openedNote = ref<DailyStat | null>(null);
const isNoteOpen = ref(false);

const showNoteMarkers = computed(
    () => visibilitySettings.value.notes && recordCounts.value.notes > 0,
);

const noteMarkers = computed(() => {
    const layout = chartLayout.value;
    if (!layout || !showNoteMarkers.value) return [];

    return sortedDailyStats.value
        .map((stat, index) => ({ stat, index, x: layout.dayPositions[index] }))
        .filter(({ stat, x }) => stat.notes?.trim() && x !== undefined);
});

// Shrink the markers when notes sit close together so that they stay apart
const noteMarkerSize = computed(() => {
    const positions = noteMarkers.value.map((marker) => marker.x);
    const gaps = positions.slice(1).map((x, i) => x - positions[i]);
    return Math.max(4, Math.min(NOTE_ROW_HEIGHT, ...gaps));
});

function formatFullDate(stat: DailyStat): string {
    return new Date(stat.log_date).toLocaleDateString("en-US", {
        weekday: "short",
        month: "short",
        day: "numeric",
        year: "numeric",
        timeZone: "UTC",
    });
}

function getNotePreview(note: string): { text: string; isCut: boolean } {
    const firstLines = note.split("\n").slice(0, NOTE_PREVIEW_LINES).join("\n");
    const text = Array.from(firstLines).slice(0, NOTE_PREVIEW_LENGTH).join("");
    const isCut = text.length < note.length;
    return { text: isCut ? `${text}...` : text, isCut };
}

// Content and position of the box describing the hovered day
const hoverBox = computed(() => {
    const layout = chartLayout.value;
    if (!layout || activeIndex.value === null) return null;

    const stat = sortedDailyStats.value[activeIndex.value];
    const x = layout.dayPositions[activeIndex.value];
    if (!stat || x === undefined) return null;

    const { sleep_duration: sleep } = stat;
    const yesNo = (value: boolean) => (value ? "Yes" : "No");
    const values = [
        { key: "weight", label: "Weight", text: stat.body_weight ? `${stat.body_weight} kg` : "-" },
        { key: "bodyFat", label: "Body Fat", text: stat.body_fat ? `${stat.body_fat}%` : "-" },
        { key: "sleep", label: "Sleep", text: sleep ? `${Math.floor(sleep / 60)}h ${sleep % 60}m` : "-" },
        { key: "mood", label: "Mood", text: `${stat.mood} / 4` },
        { key: "workout", label: "Workout", text: yesNo(stat.workout) },
        { key: "cardio", label: "Cardio", text: yesNo(stat.cardio) },
        { key: "alcohol", label: "Alcohol", text: yesNo(stat.alcohol) },
    ] as const;

    // Sit beside the day, on the side with more room, without leaving the chart
    // (on phones the box spans the full width below the chart instead)
    const width = isMobile.value ? layout.width : HOVER_BOX_WIDTH;
    const preferredLeft =
        x < layout.width / 2 ? x + HOVER_BOX_GAP : x - HOVER_BOX_GAP - width;
    const left = Math.max(0, Math.min(preferredLeft, layout.width - width));

    const note = visibilitySettings.value.notes ? stat.notes?.trim() : "";

    return {
        stat,
        x,
        left,
        width,
        date: formatFullDate(stat),
        values: values.filter(({ key }) => visibilitySettings.value[key]),
        note: note ? getNotePreview(note) : null,
    };
});

// Select the day closest to the mouse or finger
function handleChartPointer(event: PointerEvent): void {
    const layout = chartLayout.value;
    if (!layout || !chartWrapperRef.value) return;

    const x = event.clientX - chartWrapperRef.value.getBoundingClientRect().left;
    if (!layout.dayPositions.length || x < layout.left || x > layout.right) {
        activeIndex.value = null;
        return;
    }

    const distances = layout.dayPositions.map((position) => Math.abs(position - x));
    activeIndex.value = distances.indexOf(Math.min(...distances));
}

// A finger always "leaves" when lifted, so only a mouse hides the box this way
function handleChartLeave(event: PointerEvent): void {
    if (event.pointerType === "mouse") activeIndex.value = null;
}

function handleOutsidePointer(event: PointerEvent): void {
    if (!chartWrapperRef.value?.contains(event.target as Node)) {
        activeIndex.value = null;
    }
}

// Show the box when moving between note icons with the keyboard, but not when
// closing a note hands focus back to an icon that was clicked or tapped
function handleMarkerFocus(event: FocusEvent, index: number): void {
    if ((event.target as HTMLElement).matches(":focus-visible")) {
        activeIndex.value = index;
    }
}

function openNote(stat: DailyStat): void {
    activeIndex.value = null;
    openedNote.value = stat;
    isNoteOpen.value = true;
}

// Update criteria query values back to the backend service
function handleFilterChange(): void {
    router.get(
        route("charts"),
        {
            start_month: startMonthFilter.value,
            end_month: endMonthFilter.value,
        },
        {
            preserveState: true,
            preserveScroll: true,
            only: ["dailyStats", "filters"],
        },
    );
}

// Generate the operational visual mapping array rules
function generateDatasets() {
    return [
        {
            label: "Weight (kg)",
            data: sortedDailyStats.value.map((s) => s.body_weight),
            borderColor: metricColors.weight,
            backgroundColor: "rgba(249, 115, 22, 0.1)",
            yAxisID: "yWeight",
            tension: 0.1,
            hidden: !visibilitySettings.value.weight,
        },
        {
            label: "Body Fat (%)",
            data: sortedDailyStats.value.map((s) => s.body_fat),
            borderColor: metricColors.bodyFat,
            backgroundColor: "rgba(236, 72, 153, 0.1)",
            yAxisID: "yPercent",
            tension: 0.1,
            hidden: !visibilitySettings.value.bodyFat,
        },
        {
            label: "Sleep (Hours)",
            data: sortedDailyStats.value.map((s) =>
                s.sleep_duration ? s.sleep_duration / 60 : 0,
            ),
            borderColor: metricColors.sleep,
            backgroundColor: "rgba(59, 130, 246, 0.1)",
            yAxisID: "yHours",
            tension: 0.1,
            hidden: !visibilitySettings.value.sleep,
        },
        {
            label: "Mood Level",
            data: sortedDailyStats.value.map((s) => s.mood),
            borderColor: metricColors.mood,
            backgroundColor: "rgba(34, 197, 94, 0.1)",
            yAxisID: "yMood",
            tension: 0.1,
            hidden: !visibilitySettings.value.mood,
        },
        {
            label: "Workout Completed",
            data: sortedDailyStats.value.map((s) => (s.workout ? 1 : 0)),
            borderColor: metricColors.workout,
            backgroundColor: "rgba(168, 85, 247, 0.2)",
            yAxisID: "yBinary",
            type: "bar" as const,
            hidden: !visibilitySettings.value.workout,
        },
        {
            label: "Cardio Completed",
            data: sortedDailyStats.value.map((s) => (s.cardio ? 1 : 0)),
            borderColor: metricColors.cardio,
            backgroundColor: "rgba(6, 182, 212, 0.2)",
            yAxisID: "yBinary",
            type: "bar" as const,
            hidden: !visibilitySettings.value.cardio,
        },
        {
            label: "Alcohol Consumed",
            data: sortedDailyStats.value.map((s) => (s.alcohol ? 1 : 0)),
            borderColor: metricColors.alcohol,
            backgroundColor: "rgba(239, 68, 68, 0.2)",
            yAxisID: "yBinary",
            type: "bar" as const,
            hidden: !visibilitySettings.value.alcohol,
        },
    ];
}

function initializeChart(): void {
    if (!chartCanvasRef.value) return;

    if (chartInstance) {
        chartInstance.destroy();
    }

    chartInstance = new Chart(chartCanvasRef.value, {
        type: "line",
        data: {
            labels: chartLabels.value,
            datasets: generateDatasets(),
        },
        options: {
            responsive: true,
            maintainAspectRatio: false,
            interaction: { mode: "index", intersect: false },
            plugins: {
                legend: {
                    display: false,
                },
                // Replaced by the hover box in the template, which can also show notes
                tooltip: { enabled: false },
            },
            // display "auto" shows a scale only while one of its datasets is visible
            scales: {
                x: {
                    grid: { display: false },
                    ticks: {
                        padding: getDateLabelPadding(),
                        ...(isMobile.value
                            ? { maxTicksLimit: 5, maxRotation: 45, minRotation: 45, font: { size: 10 } }
                            : {}),
                    },
                },
                yWeight: {
                    type: "linear",
                    display: "auto",
                    position: "left",
                    title: { display: !isMobile.value, text: "Weight (kg)" },
                    ticks: isMobile.value ? { font: { size: 10 } } : {},
                },
                yPercent: {
                    type: "linear",
                    display: "auto",
                    position: "right",
                    title: { display: !isMobile.value, text: "Body Fat (%)" },
                    grid: { drawOnChartArea: false },
                    ticks: isMobile.value ? { font: { size: 10 } } : {},
                },
                yHours: {
                    type: "linear",
                    display: "auto",
                    position: "left",
                    title: { display: !isMobile.value, text: "Sleep (h)" },
                    grid: { drawOnChartArea: false },
                    ticks: isMobile.value ? { font: { size: 10 } } : {},
                },
                yMood: {
                    type: "linear",
                    display: "auto",
                    position: "right",
                    min: 1,
                    max: 4,
                    title: { display: !isMobile.value, text: "Mood (1-4)" },
                    grid: { drawOnChartArea: false },
                    ticks: isMobile.value ? { stepSize: 1, font: { size: 10 } } : { stepSize: 1 },
                },
                yBinary: {
                    type: "linear",
                    position: "right",
                    min: 0,
                    max: 1,
                    display: false,
                    grid: { drawOnChartArea: false },
                },
            },
        },
        plugins: [
            {
                id: "layoutReporter",
                afterLayout: (chart) => {
                    const { left, right, top, bottom } = chart.chartArea;
                    chartLayout.value = {
                        width: chart.width,
                        left,
                        right,
                        top,
                        bottom,
                        dayPositions: (chart.data.labels ?? []).map((_, index) =>
                            chart.scales.x.getPixelForValue(index),
                        ),
                    };
                },
            },
        ],
    });
}

// Make room for the note icons between the chart and its date labels
function getDateLabelPadding(): number {
    return showNoteMarkers.value ? NOTE_ROW_HEIGHT + 4 : 3;
}

function syncDateLabelPadding(chart: Chart): void {
    const ticks = chart.options.scales?.x?.ticks;
    if (ticks) ticks.padding = getDateLabelPadding();
}

// Redraw layout properties smoothly when visibility properties change
function syncVisibility(): void {
    if (!chartInstance) return;
    chartInstance.data.datasets[0].hidden = !visibilitySettings.value.weight;
    chartInstance.data.datasets[1].hidden = !visibilitySettings.value.bodyFat;
    chartInstance.data.datasets[2].hidden = !visibilitySettings.value.sleep;
    chartInstance.data.datasets[3].hidden = !visibilitySettings.value.mood;
    chartInstance.data.datasets[4].hidden = !visibilitySettings.value.workout;
    chartInstance.data.datasets[5].hidden = !visibilitySettings.value.cardio;
    chartInstance.data.datasets[6].hidden = !visibilitySettings.value.alcohol;
    syncDateLabelPadding(chartInstance);
    chartInstance.update();
}

watch(visibilitySettings, syncVisibility, { deep: true });

watch(
    () => props.dailyStats,
    () => {
        activeIndex.value = null;
        if (chartInstance) {
            chartInstance.data.labels = chartLabels.value;
            chartInstance.data.datasets = generateDatasets();
            syncDateLabelPadding(chartInstance);
            chartInstance.update();
        }
    },
    { deep: true },
);

watch(isMobile, () => initializeChart());

onMounted(() => {
    initializeChart();
    window.addEventListener("resize", handleResize);
    document.addEventListener("pointerdown", handleOutsidePointer);
});

onUnmounted(() => {
    window.removeEventListener("resize", handleResize);
    document.removeEventListener("pointerdown", handleOutsidePointer);
});
</script>

<template>
    <Head title="Metrics Charts" />

    <AuthenticatedLayout>
        <div
            class="py-12 bg-base-200 min-h-screen transition-colors duration-200"
        >
            <div class="mx-auto max-w-7xl sm:px-6 lg:px-8">
                <div
                    class="flex flex-col sm:flex-row sm:items-center sm:justify-between gap-4 mb-8 px-4 sm:px-0"
                >
                    <div>
                        <h1
                            class="text-2xl font-bold text-base-content transition-colors duration-200"
                        >
                            Analytics Charts
                        </h1>
                        <p
                            class="text-sm text-base-content/60 transition-colors duration-200"
                        >
                            Visualize trends and shifts in historical metrics
                        </p>
                    </div>

                    <div class="flex flex-wrap items-center gap-4">
                        <div class="form-control">
                            <label
                                class="label py-1 text-xs font-semibold text-base-content/50"
                                >From</label
                            >
                            <select
                                v-model="startMonthFilter"
                                @change="handleFilterChange"
                                class="select select-bordered rounded-xl bg-base-100 shadow-sm font-medium text-sm text-center pl-6 pr-10 min-w-[155px] focus:outline-none focus:ring-2 focus:ring-primary/20"
                            >
                                <option
                                    v-for="item in props.availableMonths"
                                    :key="'start-' + item.value"
                                    :value="item.value"
                                >
                                    {{ item.label }}
                                </option>
                            </select>
                        </div>

                        <div class="form-control">
                            <label
                                class="label py-1 text-xs font-semibold text-base-content/50"
                                >To</label
                            >
                            <select
                                v-model="endMonthFilter"
                                @change="handleFilterChange"
                                class="select select-bordered rounded-xl bg-base-100 shadow-sm font-medium text-sm text-center pl-6 pr-10 min-w-[155px] focus:outline-none focus:ring-2 focus:ring-primary/20"
                            >
                                <option
                                    v-for="item in props.availableMonths"
                                    :key="'end-' + item.value"
                                    :value="item.value"
                                >
                                    {{ item.label }}
                                </option>
                            </select>
                        </div>
                    </div>
                </div>

                <div class="grid grid-cols-1 lg:grid-cols-4 gap-6 px-4 sm:px-0">
                    <div
                        class="lg:col-span-1 bg-base-100 rounded-3xl border border-base-300 p-6 shadow-md h-fit flex flex-col gap-4"
                    >
                        <h3
                            class="text-xs font-bold uppercase tracking-wider text-base-content/40 mb-2"
                        >
                            Toggle Visibility
                        </h3>

                        <div class="grid grid-cols-2 gap-2 lg:grid-cols-1 lg:gap-0">
                            <label
                                class="flex items-center gap-3 cursor-pointer p-2 rounded-xl hover:bg-base-200 transition-colors"
                            >
                                <input
                                    type="checkbox"
                                    v-model="visibilitySettings.weight"
                                    class="checkbox checkbox-secondary rounded-lg"
                                />
                                <span class="text-sm font-medium text-base-content"
                                    >Weight ({{ recordCounts.weight }})</span
                                >
                            </label>

                            <label
                                class="flex items-center gap-3 cursor-pointer p-2 rounded-xl hover:bg-base-200 transition-colors"
                            >
                                <input
                                    type="checkbox"
                                    v-model="visibilitySettings.bodyFat"
                                    class="checkbox checkbox-secondary rounded-lg"
                                />
                                <span class="text-sm font-medium text-base-content"
                                    >Body Fat ({{ recordCounts.bodyFat }})</span
                                >
                            </label>

                            <label
                                class="flex items-center gap-3 cursor-pointer p-2 rounded-xl hover:bg-base-200 transition-colors"
                            >
                                <input
                                    type="checkbox"
                                    v-model="visibilitySettings.sleep"
                                    class="checkbox checkbox-info rounded-lg"
                                />
                                <span class="text-sm font-medium text-base-content"
                                    >Sleep Duration ({{ recordCounts.sleep }})</span
                                >
                            </label>

                            <label
                                class="flex items-center gap-3 cursor-pointer p-2 rounded-xl hover:bg-base-200 transition-colors"
                            >
                                <input
                                    type="checkbox"
                                    v-model="visibilitySettings.mood"
                                    class="checkbox checkbox-success rounded-lg"
                                />
                                <span class="text-sm font-medium text-base-content"
                                    >Mood Index ({{ recordCounts.mood }})</span
                                >
                            </label>

                            <label
                                class="flex items-center gap-3 cursor-pointer p-2 rounded-xl hover:bg-base-200 transition-colors"
                            >
                                <input
                                    type="checkbox"
                                    v-model="visibilitySettings.workout"
                                    class="checkbox checkbox-primary rounded-lg"
                                />
                                <span class="text-sm font-medium text-base-content"
                                    >Workout Logs ({{ recordCounts.workout }})</span
                                >
                            </label>

                            <label
                                class="flex items-center gap-3 cursor-pointer p-2 rounded-xl hover:bg-base-200 transition-colors"
                            >
                                <input
                                    type="checkbox"
                                    v-model="visibilitySettings.cardio"
                                    class="checkbox checkbox-accent rounded-lg"
                                />
                                <span class="text-sm font-medium text-base-content"
                                    >Cardio Logs ({{ recordCounts.cardio }})</span
                                >
                            </label>

                            <label
                                class="flex items-center gap-3 cursor-pointer p-2 rounded-xl hover:bg-base-200 transition-colors"
                            >
                                <input
                                    type="checkbox"
                                    v-model="visibilitySettings.alcohol"
                                    class="checkbox checkbox-error rounded-lg"
                                />
                                <span class="text-sm font-medium text-base-content"
                                    >Alcohol Logs ({{ recordCounts.alcohol }})</span
                                >
                            </label>

                            <label
                                class="flex items-center gap-3 cursor-pointer p-2 rounded-xl hover:bg-base-200 transition-colors"
                            >
                                <input
                                    type="checkbox"
                                    v-model="visibilitySettings.notes"
                                    class="checkbox checkbox-warning rounded-lg"
                                />
                                <span class="text-sm font-medium text-base-content"
                                    >Notes ({{ recordCounts.notes }})</span
                                >
                            </label>
                        </div>
                    </div>

                    <div
                        class="lg:col-span-3 bg-base-100 rounded-3xl border border-base-300 p-6 shadow-md min-h-[500px] flex flex-col justify-center"
                    >
                        <div
                            v-show="props.dailyStats.length > 0"
                            ref="chartWrapperRef"
                            class="relative w-full h-[300px] sm:h-[450px]"
                            @pointermove="handleChartPointer"
                            @pointerdown="handleChartPointer"
                            @pointerleave="handleChartLeave"
                            @pointercancel="activeIndex = null"
                        >
                            <canvas ref="chartCanvasRef"></canvas>

                            <div
                                v-if="hoverBox && chartLayout"
                                class="absolute w-px bg-base-content/20 pointer-events-none"
                                :style="{
                                    left: `${hoverBox.x}px`,
                                    top: `${chartLayout.top}px`,
                                    height: `${chartLayout.bottom - chartLayout.top}px`,
                                }"
                            ></div>

                            <button
                                v-for="marker in noteMarkers"
                                :key="'note-' + marker.stat.id"
                                type="button"
                                :aria-label="`Read note from ${formatFullDate(marker.stat)}`"
                                class="absolute flex items-center justify-center -translate-x-1/2 rounded text-amber-700 [[data-theme=dark]_&]:text-warning cursor-pointer hover:bg-warning/20 focus-visible:outline-2 focus-visible:outline-warning"
                                :style="{
                                    left: `${marker.x}px`,
                                    top: `${(chartLayout?.bottom ?? 0) + 4}px`,
                                    width: `${noteMarkerSize}px`,
                                    height: `${NOTE_ROW_HEIGHT}px`,
                                }"
                                @click="openNote(marker.stat)"
                                @focus="handleMarkerFocus($event, marker.index)"
                                @keydown.tab="activeIndex = null"
                            >
                                <svg
                                    v-if="noteMarkerSize >= 14"
                                    xmlns="http://www.w3.org/2000/svg"
                                    fill="none"
                                    viewBox="0 0 20 20"
                                    stroke-width="1.75"
                                    stroke="currentColor"
                                    stroke-linecap="round"
                                    stroke-linejoin="round"
                                    class="h-4 w-4 shrink-0"
                                >
                                    <path
                                        d="M5.5 2.5h9a1.5 1.5 0 011.5 1.5v12a1.5 1.5 0 01-1.5 1.5h-9A1.5 1.5 0 014 16V4a1.5 1.5 0 011.5-1.5zM7.5 7h5M7.5 10h5M7.5 13h3"
                                    />
                                </svg>
                                <span
                                    v-else
                                    class="h-1.5 w-1 shrink-0 rounded-full bg-current"
                                ></span>
                            </button>

                            <div
                                v-if="hoverBox"
                                class="absolute z-10 rounded-xl border border-base-content/20 bg-base-200 p-3 text-xs text-base-content shadow-xl"
                                :class="isMobile ? 'top-full' : 'top-2 pointer-events-none'"
                                :style="{
                                    left: `${hoverBox.left}px`,
                                    width: `${hoverBox.width}px`,
                                }"
                                @pointerdown.stop
                                @pointermove.stop
                            >
                                <p class="font-bold">{{ hoverBox.date }}</p>
                                <ul
                                    v-if="hoverBox.values.length"
                                    class="mt-1.5 space-y-0.5"
                                >
                                    <li
                                        v-for="item in hoverBox.values"
                                        :key="item.key"
                                        class="flex items-center gap-2"
                                    >
                                        <span
                                            class="h-2 w-2 rounded-full"
                                            :style="{ backgroundColor: metricColors[item.key] }"
                                        ></span>
                                        <span class="text-base-content/70">{{ item.label }}</span>
                                        <span class="ml-auto font-semibold">{{ item.text }}</span>
                                    </li>
                                </ul>
                                <div
                                    v-if="hoverBox.note"
                                    class="mt-2 border-t border-base-content/15 pt-2"
                                >
                                    <p class="whitespace-pre-line break-words leading-relaxed">
                                        {{ hoverBox.note.text }}
                                    </p>
                                    <template v-if="hoverBox.note.isCut">
                                        <button
                                            v-if="isMobile"
                                            type="button"
                                            class="mt-1 -mb-1 py-2 font-semibold text-amber-700 [[data-theme=dark]_&]:text-warning"
                                            @click="openNote(hoverBox.stat)"
                                        >
                                            Read full note
                                        </button>
                                        <p v-else class="mt-1 font-semibold text-amber-700 [[data-theme=dark]_&]:text-warning">
                                            Click the note icon to read it all
                                        </p>
                                    </template>
                                </div>
                            </div>
                        </div>

                        <div
                            v-if="props.dailyStats.length === 0"
                            class="text-center py-16"
                        >
                            <svg
                                class="mx-auto h-12 w-12 text-base-content/30"
                                fill="none"
                                viewBox="0 0 24 24"
                                stroke="currentColor"
                            >
                                <path
                                    stroke-linecap="round"
                                    stroke-linejoin="round"
                                    stroke-width="1.5"
                                    d="M11 3.055A9.003 9.003 0 1020.945 13H11V3.055z"
                                />
                                <path
                                    stroke-linecap="round"
                                    stroke-linejoin="round"
                                    stroke-width="1.5"
                                    d="M20.488 9H15V3.512A9.025 9.025 0 0120.488 9z"
                                />
                            </svg>
                            <h3
                                class="mt-2 text-sm font-semibold text-base-content"
                            >
                                No data within selected timeframe
                            </h3>
                            <p class="mt-1 text-sm text-base-content/50">
                                Try widening your monthly filters to map active
                                entries.
                            </p>
                        </div>
                    </div>
                </div>
            </div>
        </div>

        <Modal :show="isNoteOpen" max-width="lg" @close="isNoteOpen = false">
            <div v-if="openedNote" class="p-6">
                <h2 class="text-lg font-bold">
                    {{ formatFullDate(openedNote) }}
                </h2>
                <p
                    class="mt-3 max-h-[60vh] overflow-y-auto whitespace-pre-line break-words text-sm leading-relaxed"
                >
                    {{ openedNote.notes }}
                </p>
                <div class="mt-6 flex justify-end">
                    <button
                        type="button"
                        class="rounded-xl border border-base-300 px-4 py-2 text-sm font-semibold text-base-content/70 hover:bg-base-200 hover:text-base-content transition-colors duration-200"
                        @click="isNoteOpen = false"
                    >
                        Close
                    </button>
                </div>
            </div>
        </Modal>
    </AuthenticatedLayout>
</template>
