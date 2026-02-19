<script setup>
import{Music, Home, User, Star, Heart, Settings2} from "lucide-vue-next"
</script>

<template>
    <section class="bg-[#212529] p-12 text-white space-y-6">
        <h2 class="text-5xl text-center font-bold bg-gradient-to-r from-[#ff5070] to-[#ffb911] bg-clip-text text-transparent mb-6">Dance Style</h2>
        <p class="text-center text-xl">Explore our diverse range of dance styles for all skill levels</p>

        <div class="grid grid-cols-1 md:grid-cols-2 lg:grid-cols-4 gap-4 *:transition-transform *:duration-300 *:ease-in-out *:hover:-translate-y-2">
            <div class="bg-[#2c3034] flex flex-col items-center p-6 gap-2 rounded-lg">
                <Music class="w-12 h-12 text-[#f9893b] mb-4" />
                <h3 class="text-3xl font-semibold text-white">Hip Hop</h3>
                <p class="text-center">Experience the energy and creativity of hip hop dance, a dynamic style that blends street dance with urban culture.</p>
                <button class="bg-gradient-to-r from-[#ff5070] to-[#ffb911] text-white px-4 py-2 rounded-full hover:bg-[#ff5070] transition-colors">More Details</button>
            </div>
            <div class="bg-[#2c3034] flex flex-col items-center p-6 gap-2 rounded-lg">
                <User class="w-12 h-12 text-[#f9893b] mb-4" />
                <h3 class="text-3xl font-semibold text-white">Ballet</h3>
                <p class="text-center">Discover the grace and elegance of ballet, a classical dance form that emphasizes technique and artistic expression.</p>
                <button class="bg-gradient-to-r from-[#ff5070] to-[#ffb911] text-white px-4 py-2 rounded-full hover:bg-[#ff5070] transition-colors">More Details</button>
            </div>
            <div class="bg-[#2c3034] flex flex-col items-center p-6 gap-2 rounded-lg">
                <Music class="w-12 h-12 text-[#f9893b] mb-4" />
                <h3 class="text-3xl font-semibold text-white">Contemporary</h3>
                <p class="text-center">Experience the energy and creativity of contemporary dance, a modern form that blends classical and modern techniques.</p>
                <button class="bg-gradient-to-r from-[#ff5070] to-[#ffb911] text-white px-4 py-2 rounded-full hover:bg-[#ff5070] transition-colors">More Details</button>
            </div>
            <div class="bg-[#2c3034] flex flex-col items-center p-6 gap-2 rounded-lg">
                <Music class="w-12 h-12 text-[#f9893b] mb-4" />
                <h3 class="text-3xl font-semibold text-white">Hip Hop</h3>
                <p class="text-center">Experience the energy and creativity of hip hop dance, a dynamic style that blends street dance with urban culture.</p>
                <button class="bg-gradient-to-r from-[#ff5070] to-[#ffb911] text-white px-4 py-2 rounded-full hover:bg-[#ff5070] transition-colors">More Details</button>
            </div>
            <div class="bg-[#2c3034] flex flex-col items-center p-6 gap-2 rounded-lg">
                <Music class="w-12 h-12 text-[#f9893b] mb-4" />
                <h3 class="text-3xl font-semibold text-white">Hip Hop</h3>
                <p class="text-center">Experience the energy and creativity of hip hop dance, a dynamic style that blends street dance with urban culture.</p>
                <button class="bg-gradient-to-r from-[#ff5070] to-[#ffb911] text-white px-4 py-2 rounded-full hover:bg-[#ff5070] transition-colors">More Details</button>
            </div>
            <div class="bg-[#2c3034] flex flex-col items-center p-6 gap-2 rounded-lg">
                <Star class="w-12 h-12 text-[#f9893b] mb-4" />
                <h3 class="text-3xl font-semibold text-white">Hip Hop</h3>
                <p class="text-center">Experience the energy and creativity of hip hop dance, a dynamic style that blends street dance with urban culture.</p>
                <button class="bg-gradient-to-r from-[#ff5070] to-[#ffb911] text-white px-4 py-2 rounded-full hover:bg-[#ff5070] transition-colors">More Details</button>
            </div>
            <div class="bg-[#2c3034] flex flex-col items-center p-6 gap-2 rounded-lg">
                <Settings2 class="w-12 h-12 text-[#f9893b] mb-4" />
                <h3 class="text-3xl font-semibold text-white">Hip Hop</h3>
                <p class="text-center">Experience the energy and creativity of hip hop dance, a dynamic style that blends street dance with urban culture.</p>
                <button class="bg-gradient-to-r from-[#ff5070] to-[#ffb911] text-white px-4 py-2 rounded-full hover:bg-[#ff5070] transition-colors">More Details</button>
            </div>
            <div class="bg-[#2c3034] flex flex-col items-center p-6 gap-2 rounded-lg">
                <Heart class="w-12 h-12 text-[#f9893b] mb-4" />
                <h3 class="text-3xl font-semibold text-white">Hip Hop</h3>
                <p class="text-center">Experience the energy and creativity of hip hop dance, a dynamic style that blends street dance with urban culture.</p>
                <button class="bg-gradient-to-r from-[#ff5070] to-[#ffb911] text-white px-4 py-2 rounded-full hover:bg-[#ff5070] transition-colors">More Details</button>
            </div>
        </div>
    </section>

</template>

<style scoped>
</style>