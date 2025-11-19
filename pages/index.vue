<!-- pages/index.vue -->



<template>
 <div class="container">
   <HeaderView />
   <h2 style="margin-top: 15px">Comic Catalog by GaMa</h2>
    <p>This website provides information about comics, some of their characters and the illustrators related.</p>
    <ul>
      <li> <NuxtLink to="/comics_index">Comics information</NuxtLink></li>
      <li> <NuxtLink to="/illustrators_index">Illustrators information</NuxtLink></li>
      <li> <NuxtLink to="/characters_index">Characters information</NuxtLink></li>
    </ul>
   <FooterView />
 </div>
</template>