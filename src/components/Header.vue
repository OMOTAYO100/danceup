<script setup>

</script>

<template>
    <header class="p-4 px-12 bg-black text-white relative flex items-center justify-between gap-y-5 lg:gap-y-20">
    <h2 class="text-2xl font-semibold bg-gradient-to-r from-[#ff5070] to-[#ffb911] bg-clip-text text-transparent ">Rhythmix Dance</h2>
    <nav class="">
      <ul class=" flex flex-col items-start sm:items-center fixed  gap-6 top-0 right-0 bg-[#0a0a16] backdrop-blur-lg p-24 z-30 scale-y-100 origin-top transition-transform duration-300 sm:flex-row sm:static sm:scale-y-100 sm:backdrop-blur-0 sm:p-2 sm:bg-transparent">
        <li class="text-xl font-semibold relative before:content-[''] before:absolute before:left-0 before:bottom-0 before:translate-y-3/4 before:w-14 before:h-1 before:bg-[#ff5070] before:rounded-full"><a href="#">Home</a></li>
        <li class="text-xl font-semibold relative hover:before:content-[''] hover:before:absolute hover:before:left-0 hover:before:bottom-0 hover:before:translate-y-3/4 hover:before:w-14 hover:before:h-1 hover:before:bg-[#ff5070] hover:before:rounded-full hover:transition-transform hover:duration-300"><a href="#">About</a></li>
        <li class="text-xl font-semibold relative hover:before:content-[''] hover:before:absolute hover:before:left-0 hover:before:bottom-0 hover:before:translate-y-3/4 hover:before:w-14 hover:before:h-1 hover:before:bg-[#ff5070] hover:before:rounded-full hover:transition-transform hover:duration-300"><a href="#">Style</a></li>
        <li class="text-xl font-semibold relative hover:before:content-[''] hover:before:absolute hover:before:left-0 hover:before:bottom-0 hover:before:translate-y-3/4 hover:before:w-14 hover:before:h-1 hover:before:bg-[#ff5070] hover:before:rounded-full hover:transition-transform hover:duration-300"><a href="#">Schedule</a></li>
        <li class="text-xl font-semibold relative hover:before:content-[''] hover:before:absolute hover:before:left-0 hover:before:bottom-0 hover:before:translate-y-3/4 hover:before:w-14 hover:before:h-1 hover:before:bg-[#ff5070] hover:before:rounded-full hover:transition-transform hover:duration-300"><a href="#">Instructor</a></li>
        <li class="text-xl font-semibold relative hover:before:content-[''] hover:before:absolute hover:before:left-0 hover:before:bottom-0 hover:before:translate-y-3/4 hover:before:w-14 hover:before:h-1 hover:before:bg-[#ff5070] hover:before:rounded-full hover:transition-transform hover:duration-300"><a href="#">Pricing</a></li>
        <li class="text-xl font-semibold relative hover:before:content-[''] hover:before:absolute hover:before:left-0 hover:before:bottom-0 hover:before:translate-y-3/4 hover:before:w-14 hover:before:h-1 hover:before:bg-[#ff5070] hover:before:rounded-full hover:transition-transform hover:duration-300"><a href="#">Contact</a></li>
        <button class="bg-gradient-to-r from-[#ff5070] to-[#ffb911] p-2 rounded-full">Join Now</button>
      </ul>
    </nav>
    <div class="hamburger fixed right-4 z-50 flex flex-col cursor-pointer sm:hidden">
      <div class="line w-8 h-1 bg-white my-1 rounded-full"></div>
      <div class="line w-8 h-1 bg-white my-1 rounded-full"></div>
      <div class="line w-8 h-1 bg-white my-1 rounded-full"></div>
    </div>
    <div class="dark-mode-toggle ">
      <input type="checkbox" id="dark-mode-toggle" class="cursor-pointer relative appearance-none w-14 h-6 bg-gradient-to-r from-[#ff5070] to-[#ffb911] duration-500 rounded-full before:absolute before:h-6 before:w-6 before:bg-slate-300 before:rounded-full before:scale-110 checked:before:translate-x-8 before:duration-300 checked:before:bg-black checked:bg-white">
    </div>
  </header>
</template>

<style scoped>
</style>