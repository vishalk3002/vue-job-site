<script setup>
import JobListings from "@/components/JobListings.vue";
import { onMounted } from "vue";
import { useRoute, useRouter } from "vue-router";
import { useToast } from "vue-toastification";

const route = useRoute();
const router = useRouter();
const toast = useToast();

onMounted(() => {
  if (route.query.deleted === "true") {
    toast.success("Job Deleted Successfully", {
      timeout: 3000,
      onClose: () => {
        router.replace("/jobs");
      },
    });
  }
});
</script>

<template>
  <JobListings />
</template>
