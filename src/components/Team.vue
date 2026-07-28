<template>
<section class="max-w-7xl mx-auto py-20 px-10">
<h2 class="text-5xl text-yellow-500 mb-10">队伍风采</h2>
<div class="grid md:grid-cols-4 gap-5">
<div v-for="i in 4"
class="h-72 bg-neutral-900 flex items-center justify-center">
TEAM IMAGE {{i}}
</div>
</div>
</section>
</template>