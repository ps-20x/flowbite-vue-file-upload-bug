<template>
  <div class="relative">
    <p
      v-if="isUploading === true"
      class="absolute top-1/2 left-1/2 z-50 flex -translate-x-1/2 -translate-y-1/2 rounded-lg p-4 font-bold"
    >
      Files are uploaded
    </p>
    <div :class="{ 'pointer-events-none opacity-40': isUploading === true }">
      <FwbFileInput v-model="files" class="mt-6" dropzone multiple accept="image/*,.pdf" />
      <div v-if="files.length !== 0" class="mt-4 border border-gray-300 dark:border-gray-600 p-2 rounded-md">
        Files selected
        <div v-for="file in files" :key="file">
          {{ file.name }}
        </div>
      </div>
      <div class="mt-6 flex gap-4">
        <button class="max-w-64" :disabled="isUploading" @click="handleReset">
          Reset
        </button>
        <button
          class="max-w-64"
          :disabled="isDisabledUpload"
          @click="handleSubmit"
        >
          Start Upload
        </button>
      </div>
    </div>
  </div>
</template>

<script setup lang="ts">
import { computed, ref } from 'vue';
import { FwbFileInput } from 'flowbite-vue';

const files = ref<File[]>([]);
const isUploading = ref(false);
const isEmpty = computed(() => files.value === null || files.value.length === 0);
const isDisabledUpload = computed(() => isEmpty.value === true || isUploading.value === true);

function handleReset(): void {
  files.value = [];
}

function handleSubmit(): void {
  if (isEmpty.value === true) {
    console.error('error');

    return;
  }

  isUploading.value = true;
  new Promise((resolve) => {return resolve})
    .then(() => {
      console.log('success');
    })
    .catch(() => {
      console.log('error');
    })
    .finally(() => {
      files.value = [];
      isUploading.value = false;
    });
}
</script>

<style scoped></style>
