<template>
<section class="max-w-7xl mx-auto py-20 px-10">
<h2 class="text-5xl text-yellow-500 mb-10">新闻动态</h2>
<div class="grid md:grid-cols-2 gap-10">
<div class="h-80 bg-neutral-900 flex items-center justify-center">
NEWS IMAGE
</div>
<div>
<div v-for="i in 5" class="border-b border-gray-700 py-5">
新闻标题 {{i}}
</div>
</div>
</div>
</section>
</template>