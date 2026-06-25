<script setup>
import { RouterLink } from "vue-router";
//import jobData from "@/jobs2.json";
import { ref, defineProps, onMounted, reactive } from "vue";
import JobListing from "./JobListing.vue";
//getting the loader
import { PulseLoader } from "vue-spinner";
import axios from "axios";

//making the jobData fom json file reactive
//const jobs = ref(jobData);

defineProps({
  limit: Number,
  showButton: {
    type: Boolean,
    default: false,
  },
});

/* const jobs = ref([]);

onMounted(async () => {
  try {
    const response = await axios.get("http://localhost:5000/jobs");
    jobs.value = response.data;
  } catch (error) {
    console.error("Error fetching jobs", error);
  }
}); */

//using reactive
const state = reactive({
  jobs: [],
  isLoading: true,
});

onMounted(async () => {
  try {
    const response = await axios.get("/api/jobs");
    state.jobs = response.data;
  } catch (error) {
    console.error("Error fetching jobs", error);
  } finally {
    state.isLoading = false;
  }
});
</script>

<template>
  <section class="bg-blue-50 px-4 py-10">
    <div class="container-xl lg:container m-auto">
      <h2 class="text-3xl font-bold text-green-500 mb-6 text-center">
        Browse Jobs
      </h2>

      <!-- Show Loading spinner while loading is true -->
      <div v-if="state.isLoading" class="text-center text-gray-500 py-6">
        <PulseLoader />
      </div>

      <!-- Show job listing when done loading -->
      <!-- <div class="grid grid-cols-1 gap-6 md:grid-cols-3"> -->
      <div v-else class="bg-gray-100 rounded-xl col-span-3 space-y-9">
        <!--  <JobListing
          v-for="job in jobs.slice(0, limit || jobs.length)"
          :key="job.id"
          :job="job"
        /> -->

        <!-- with reactive -->
        <JobListing
          v-for="job in state.jobs.slice(0, limit || state.jobs.length)"
          :key="job.id"
          :job="job"
        />
      </div>
    </div>
    <section v-if="showButton" class="m-auto max-w-lg my-10 px-6">
      <RouterLink
        to="/jobs"
        class="block bg-black text-white text-center py-4 px-6 rounded-xl hover:bg-gray-700"
        >View All Jobs</RouterLink
      >
    </section>
  </section>
</template>
