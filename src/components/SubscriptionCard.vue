<script setup>
defineProps([
    "header",
    "storage",
    "price",
    "active"
]);
</script>

<template>
    <div class="p-3 bg-gray-700 rounded-xl w-70" :class="{'bg-purple-700': active, }">
        <div class="rounded-xl bg-gray-800 py-10 flex flex-col items-center">
            <p class="text-white">{{ header }}</p>
            <div class="mt-10 mb-15 flex flex-col items-center text-white">
                <h1 class="text-[50px] font-serif">{{ storage }}</h1>
                <p class="mb-5">{{ price }}</p>
                <button class="px-10 py-3 rounded-md border-purple-700 border" :class="{'bg-purple-700': active, }">Purchase</button>
            </div>
            <span class="w-full border-t-2 border-gray-700"></span>
            <div class="text-white pt-8 flex flex-col items-center gap-4">
                <p><i class="fa-solid fa-check mr-2"></i>{{ storage }}</p>
                <p><i class="fa-solid fa-check mr-2"></i>Option to add members</p>
                <p><i class="fa-solid fa-check mr-2"></i>Extra member benefits</p>
            </div>
        </div>
    </div>
</template>

<style scoped></style>
