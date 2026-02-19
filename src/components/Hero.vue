<script setup>
import gymHeadline from "../utils/gymHeadlines.js";
console.log(gymHeadline)
const randomNumber = Math.floor(Math.random() * gymHeadline.length);
const randomHeadline = gymHeadline[randomNumber];


</script>

<template>
<main class="h-screen p-8  bg-[url('./assets/Gym.jpg')] bg-cover bg-center flex items-center justify-center text-center" >
    <div>
        <h1 class="bg-gradient-to-r from-[#ff5070] to-[#ffb911] bg-clip-text text-transparent text-5xl font-bold">Move. Feel. Dance.</h1>
        <p class="text-3xl text-white mt-4 w-[65%] mx-auto">{{ randomHeadline }}</p>
        <div class="flex gap-4 mt-6 justify-center" >
            <button class="mt-6 bg-gradient-to-r from-[#ff5070] to-[#ffb911] text-white px-6 py-2 rounded-full text-lg font-semibold transition-transform ease-in-out duration-300 hover:-translate-y-1">Join Now</button>
        <button class="mt-6 border-2 border-[#01e2fc] text-[#01e2fc] px-6 py-2 rounded-full text-lg font-semibold transition-transform ease-in-out duration-300 hover:-translate-y-1 hover:bg-[#05d1eb] hover:text-white">Book a Trial Class</button>
        </div>
    </div>
</main>
</template>

<style scoped>

</style>
