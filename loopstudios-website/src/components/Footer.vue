<script setup>
    const menuItems = ["About","Careers","Events","Product","Support"];
</script>

<template>
    <footer class="bg-black">
        <div class="max-w-6xl mx-auto px-6 py-10 text-white">
            <div class="flex flex-col items-center space-y-6 md:flex-row md:justify-between md:space-y-0">

                <div class="flex flex-col items-center space-y-6 md:items-start">
                    <img src="../assets/logo.svg" alt="" class="w-40">

                    <div class="flex flex-col item-center space-y-3 md:flex-row md:space-y-0 md:space-x-6">
                        <a 
                        v-for="item in menuItems"
                        :key="item"
                         href="#"
                         class="hover:underline"
                         
                         >
                            {{ item }}
                        </a>
                    </div>
                    
                </div>
                <!-- right -->
                 <div class="flex flex-col items-center space-y-6 md:items-end">
                    <div class="flex space-x-4">
                    <img src="../assets/icon-facebook.svg" alt="" class="cursor-pointer">
                    <img src="../assets/icon-twitter.svg" alt="" class="cursor-pointer">
                    <img src="../assets/icon-pinterest.svg" alt="" class="cursor-pointer">
                    <img src="../assets/icon-instagram.svg" alt="" class="cursor-pointer">
                </div>  
                <p class="text-sm text-gray-400">
                     © 2026 Loopstudios. All rights reserved.
                </p>
                 </div>
                
            </div>
        </div>
    </footer>

</template>

<style scoped></style>