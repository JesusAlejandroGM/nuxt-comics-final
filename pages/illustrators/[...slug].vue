<!-- pages/illustrators/[...slug].vue -->
<template>
  <div class="container">
    <HeaderView />
    <div class="row">
      <ContentDoc v-slot="{ doc }">
        <div class="three columns">
          <img 
            class="u-max-full-width" 
            :src="doc.image ? '/images/' + doc.image : '/images/default.png'" 
            :alt="doc.name || 'Illustrator portrait'" 
          />
        </div>

        <div class="six columns">
          <h4>{{ doc.name }}</h4>

          <p>
            <span v-if="doc.nationality">Nationality: {{ doc.nationality }}<br /></span>
            <span v-if="doc.birth_year">Born: {{ doc.birth_year }}<br /></span>
            <span v-if="doc['artistic style']">Artistic style: {{ doc['artistic style'] }}</span>
          </p>

          <div v-if="doc.career">
            <h5>Career</h5>
            <p>{{ doc.career }}</p>
          </div>

          <div v-if="doc.comic && doc.comic.length">
            <h5>Comics</h5>
            <ul>
              <li v-for="(comic, index) in doc.comic" :key="doc.comicId[index]">
                <NuxtLink :to="'/comics/' + doc.comicId[index]">
                  {{ comic }}
                </NuxtLink>
              </li>
            </ul>
          </div>

          <h5>Description</h5>
          <ContentRenderer :value="doc" />
        </div>
      </ContentDoc>
    </div>
    <utteranc/>
    <FooterView />
  </div>
</template>
