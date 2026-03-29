<template>
  <header-main></header-main>
  <section-about></section-about>
  <section-hiring></section-hiring>
  <section-teams></section-teams>
  <section-views-design></section-views-design>
  <section-examples></section-examples>
  <section-blog></section-blog>
  <footer-main></footer-main>
  <section-author></section-author>
</template>

<script lang="ts">
import HeaderMain from '@/components/header/HeaderMain.vue';
import SectionAbout from '@/components/HomeContent/SectionAbout.vue';
import SectionHiring from '@/components/HomeContent/SectionHiring.vue';
import SectionTeams from '@/components/HomeContent/SectionTeams.vue';
import SectionViewsDesign from '@/components/HomeContent/SectionViewsDesign.vue';
import SectionExamples from '@/components/HomeContent/SectionExamples.vue';
import SectionBlog from '@/components/HomeContent/SectionBlog.vue';
import FooterMain from '@/components/footer/FooterMain.vue';
import SectionAuthor from '@/components/HomeContent/SectionAuthor.vue';

export default {
  name: "HomePage",
  components: {
    HeaderMain,
    SectionAbout,
    SectionHiring,
    SectionTeams,
    SectionViewsDesign,
    SectionExamples,
    SectionBlog,
    FooterMain,
    SectionAuthor,
  },
}
</script>

<style lang="scss" scoped></style>
