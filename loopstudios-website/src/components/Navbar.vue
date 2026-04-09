<script setup>
    defineProps({
        menuItems:{
            type: Array,
            required:true,
        },
    });
</script>
   
<template>
     <section class="bg-[url(assets/mobile/image-hero.jpg)] bg-no-repeat bg-cover md:bg-[url(assets/desktop/image-hero.jpg)] md:bg-no-repeat md:bg-cover">
       <div class="container max-w-6xl mx-auto px-6 py-12">
            <nav class="flex items-center justify-between font-bold text-white">

                <img src="../assets/logo.svg" alt="Loopstudios Logo">
                <div class="hidden h-10 font-sans md:flex md:space-x-8">
                    <div v-for="item in menuItems" :key="item.name" class="group">
                        <a :href="item.link">{{ item.name }}</a>
                        <div class="mx-2 group-hover:border-b group-hover:border-blue-50"></div>
                    </div>
                </div>



        </nav>
            <div class="mx-2 mt-20 md:mt-32">
                <div class="max-w-lg p-4 font-sans text-4xl text-white uppercase border-2 md:p-10 md:text-6xl">
                    immersive experiences that deliver
                </div>
            </div>
       </div>
        
     </section>

</template>

<style scoped>

</style>