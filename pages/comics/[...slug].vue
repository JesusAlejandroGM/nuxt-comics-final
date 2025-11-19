<!-- pages/comics/[...slug].vue -->
<template>

<div hidden id="snipcart" data-api-key="TU_API_KEY"></div>


  <div class="container">
    <HeaderView />

    <div class="row">
      <ContentDoc v-slot="{ doc }">

        <div class="three columns">
          <img 
            class="u-max-full-width" 
            :src="doc.image ? '/images/' + doc.image : '/images/default.png'" 
            :alt="doc.title || 'Comic cover'" 
          />
        </div>

        <div class="six columns">

          <h4>{{ doc.title }}</h4>

          <p v-if="doc.illustrator && doc.IllustratorId">
            Illustrated by: 
            <NuxtLink :to="'/illustrators/' + doc.IllustratorId">
              {{ doc.illustrator }}
            </NuxtLink>
          </p>

          <p>
            <span v-if="doc.genre">Genre: {{ doc.genre }}<br /></span>
            <span v-if="doc.chapters">Chapters: {{ doc.chapters }}<br /></span>
            <span v-if="doc.format">Format: {{ doc.format }}<br /></span>
            <span v-if="doc.year">Year: {{ doc.year }}</span>
          </p>

          <p v-if="doc.character && doc.character.length">
            Main characters:
            <span v-for="(char, index) in doc.character" :key="doc.characterId[index]">
              <NuxtLink :to="'/characters/' + doc.characterId[index]">
                {{ char }}
              </NuxtLink>
              <span v-if="index < doc.character.length - 1">, </span>
            </span>
          </p>

          <h5>Synopsis</h5>
          <ContentRenderer :value="doc" />

          <h5>Precio: ₡<span v-if="doc.price">{{ doc.price }}</span></h5>

          <!-- ✅ BOTÓN SNIPCART (Añadido del archivo de libros) -->
          <button 
            class="snipcart-add-item mt-4 bg-white border 
            border-gray-200 d hover:shadow-lg text-gray-700 
            font-semibold py-2 px-4 rounded shadow"
            :data-item-id="doc.id"
            :data-item-price="doc.price"
            :data-item-description="doc.description"
            :data-item-image="'/images/' + doc.image"
            :data-item-name="doc.title"
          >
            Buy Me!
          </button>

        </div>

        <div class="two columns"></div>

      </ContentDoc>
    </div>

    <app />
    <utteranc />
    <FooterView />
  </div>
</template>
