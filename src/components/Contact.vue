<script setup>
</script>

<template>
  <section class="py-16 bg-[#1c1f23] text-white">
      <h1 class="text-4xl font-bold text-center bg-gradient-to-r from-[#ff5070] to-[#ffb911] bg-clip-text text-transparent">Contact Us</h1>
    <p class="text-center text-xl mt-4">Have questions or want to learn more? Reach out to us!</p>


<div class="flex flex-col md:flex-row items-stretch h-full justify-center gap-8 mt-8 p-6">

 
  <form class="w-full md:w-1/2 bg-[#2c3034] space-y-4 p-6 rounded-lg shadow-lg">
    
    <div class="flex flex-col md:flex-row gap-4">
      <input type="text" name="name" required placeholder="Your Name"
        class="w-full p-3 rounded-lg bg-[#383c40] text-white outline-none focus:ring-2 focus:ring-[#ff5070]" />
      
      <input type="email" name="email" required placeholder="Your Email"
        class="w-full p-3 rounded-lg bg-[#383c40] text-white outline-none focus:ring-2 focus:ring-[#ff5070]" />
    </div>

    <input type="tel" name="phone" required placeholder="Your Phone Number"
      class="w-full p-3 rounded-lg bg-[#383c40] text-white outline-none focus:ring-2 focus:ring-[#ff5070]" />

    <textarea name="message" required rows="5" placeholder="Your Message"
      class="w-full p-3 rounded-lg bg-[#383c40] text-white outline-none focus:ring-2 focus:ring-[#ff5070] resize-none"></textarea>

    <button type="submit"
      class="w-full bg-gradient-to-r from-[#ff5070] to-[#ffb911] text-white px-6 py-3 rounded-full text-lg font-semibold transition-transform duration-300 hover:-translate-y-1">
      Send Message
    </button>

  </form>

  
  <div class="w-full md:w-1/2 text-white p-6 bg-[#2c3034] rounded-lg shadow-lg">

    <h2 class="text-xl font-semibold mb-2">Studio Location</h2>
    <p>123 Dance Street, Cityville, Country</p>

    <h2 class="text-xl font-semibold mt-6 mb-2">Contact Information</h2>
    <div>
      <p>Email: info@dancestudio.com</p>
      <p>Phone: (123) 456-7890</p>
      <p>Mon-Sat: 8:00 AM - 10:00 PM</p>
      <p>Sun: 10:00 AM - 6:00 PM</p>
    </div>

    <h2 class="text-xl font-semibold mt-6 mb-2">Follow Us</h2>
    <div class="flex flex-wrap gap-4">
      <a href="#" class="bg-[#424549] transition-all p-2 rounded-full hover:bg-amber-300"><i class="fa-brands fa-facebook-f"></i></a>
      <a href="#" class="bg-[#424549]  transition-all p-2 rounded-full hover:bg-amber-300"><i class="fa-brands fa-instagram"></i></a>
      <a href="#" class="bg-[#424549]  transition-all p-2 rounded-full hover:bg-amber-300"><i class="fa-brands fa-twitter"></i></a>
      <a href="#" class="bg-[#424549]  transition-all p-2 rounded-full hover:bg-amber-300"><i class="fa-brands fa-youtube"></i></a>
      <a href="#" class="bg-[#424549]  transition-all p-2 rounded-full hover:bg-amber-300"><i class="fa-brands fa-linkedin"></i></a>
    </div>

  </div>

</div>

  </section>

</template>

<style scoped>
</style>