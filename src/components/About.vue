<template>
<section class="max-w-7xl mx-auto py-32 px-10">
<div class="grid md:grid-cols-2 gap-20">
<div>
<h2 class="text-5xl text-yellow-500">关于我们</h2>
<p class="mt-10 text-gray-300 leading-10">
风云英歌队致力于传统文化传承，展示英歌舞艺术魅力。
</p>
</div>
<div class="h-96 bg-neutral-900 flex items-center justify-center">
ABOUT IMAGE
</div>
</div>

<div class="grid grid-cols-4 gap-5 mt-20">
<div v-for="i in 4" class="border border-yellow-700 p-8 text-center">
文化模块{{i}}
</div>
</div>
</section>
</template>