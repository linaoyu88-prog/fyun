<template>
<header class="fixed top-0 w-full z-50 bg-black/50">
<div class="max-w-[1400px] mx-auto px-10 py-5 flex justify-between">
<img src="/images/logo.png" class="w-40"/>
<nav class="hidden md:flex gap-10 text-yellow-300">
<span v-for="x in menus">{{x}}</span>
</nav>
</div>
</header>
</template>

<script setup>
const menus=["首页","关于我们","团队风采","英歌文化","演出信息","新闻动态","联系我们"]
</script>