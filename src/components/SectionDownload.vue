<template>
  <Section>
    <SectionTitle>
      Extensions
    </SectionTitle>
    <SectionRightPart>
      <p class="intro">
        Installez gratuitement l'extension sur Chrome ou Firefox : elle analyse
        les annonces que vous consultez et affiche le prix maximum autorisé.
      </p>
      <ButtonGroup />
    </SectionRightPart>
  </Section>
</template>

<script setup>
import Section from "@/shared/SectionItem.vue";
import SectionRightPart from "@/shared/SectionRightPartItem.vue";
import SectionTitle from "@/shared/SectionTitleItem.vue";
import ButtonGroup from '@/components/ButtonGroup.vue'
</script>

<style lang="scss" scoped>
.intro {
  margin-bottom: 1.25rem;
}
</style>
