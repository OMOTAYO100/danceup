<script setup>
import { ref, computed, onMounted, onUnmounted } from "vue";
import testimonials from "../utils/Testimonial.js";

const currentIndex = ref(0);

const currentTestimonial = computed(() => {
  return testimonials[currentIndex.value];
});

let interval;

onMounted(() => {
  interval = setInterval(() => {
    currentIndex.value =
      (currentIndex.value + 1) % testimonials.length;
  }, 5000);
});

onUnmounted(() => {
  clearInterval(interval);
});
</script>

<template>
  <section class="p-12 bg-[#212529] text-white">
    <h1
      class="text-3xl sm:text-5xl font-bold mb-4 text-center bg-gradient-to-r from-[#ff5070] to-[#ffb911] bg-clip-text text-transparent"
    >
      Testimonials
    </h1>

    <p class="mb-8 text-center text-xl">
      Hear from our students about their dance journey with us
    </p>

    <div class="flex justify-center">
      <figure
        class="border rounded-lg overflow-hidden shadow-md shadow-[#ff9052] bg-[#212529] p-5 max-w-3xl transition-transform duration-300 ease-in-out hover:-translate-y-2"
      >
        <blockquote class="text-lg italic text-white">
          "{{ currentTestimonial.message }}"
        </blockquote>

        <div class="flex items-center gap-2 mt-4">
            <img
                class="h-16 w-16 rounded-full object-cover mt-4"
                :src="currentTestimonial.Image"
                alt="testimonial-author"
            />
    
            <figcaption class="text-sm font-semibold mt-2 text-white">
                - {{ currentTestimonial.author }}
            </figcaption>
        </div>
      </figure>
    </div>
  </section>
</template>
