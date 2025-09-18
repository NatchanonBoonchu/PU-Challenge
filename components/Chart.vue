<script setup>
import { ref, onMounted } from "vue";
import { Bar } from "vue-chartjs";
import {
  Chart as ChartJS,
  Title,
  Tooltip,
  Legend,
  BarElement,
  CategoryScale,
  LinearScale,
} from "chart.js";
import * as d3 from "d3";

ChartJS.register(Title, Tooltip, Legend, BarElement, CategoryScale, LinearScale);

const chartData = ref({
  labels: [],
  datasets: [
    {
      label: "จำนวนคดี",
      data: [],
      backgroundColor: "black",
    },
  ],
});

const chartOptions = {
  responsive: true,
  plugins: {
    legend: { display: false },
    title: { display: false },
    tooltip: { enabled: false },
  },
  scales: {
    x: {
      grid: {
        display: false 
      },
      border: {
        display: true,       
        color: "darkgray", 
        width: 1,
      },
      title: {
        display: true,
        text: "ปี",
        font: { size: 14 },
      },
      ticks: {
        font: { size: 12 },
      },
    },
    y: {
      grid: {
        display: false 
      },
      border: {
        display: true,       
        color: "darkgray", 
        width: 1,
      },
      beginAtZero: true,
      title: {
        display: true,
        text: "จำนวนคดี",
        font: { size: 14 },
      },
      ticks: {
        font: { size: 12 },
      },
    },
  },
};

onMounted(async () => {
  try {
    const csvUrl = new URL("@/assets/112-cases-by-year.csv", import.meta.url).href;
    const data = await d3.csv(csvUrl);
    
    chartData.value.labels = data.map((d) => d.year);
    chartData.value.datasets[0].data = data.map((d) => +d.cases);
  } catch (err) {
    console.error("Error loading CSV:", err);
  }
});
</script>

<template>
  <Bar v-if="chartData.labels.length" :data="chartData" :options="chartOptions" />
</template>
