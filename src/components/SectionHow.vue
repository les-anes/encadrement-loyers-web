<template>
  <Section class="section-how">
    <SectionTitle>Comment ?</SectionTitle>
    <SectionRightPart>
      <iframe
        width="560"
        height="315"
        src="https://www.youtube.com/embed/HL7YEsiLKo8?si=D9JBO9tLz5CI7kPs"
        title="YouTube video player"
        frameborder="0"
        allow="accelerometer; autoplay; clipboard-write; encrypted-media; gyroscope; picture-in-picture; web-share"
        referrerpolicy="strict-origin-when-cross-origin"
        allowfullscreen
      />
      <p
        class="mt-4"
      >
        Une extension navigateur gratuite, disponible sur Chrome et Firefox,
        qui analyse les annonces des principaux sites de location et affiche
        directement le prix maximum autorisé.
      </p>
      <p>
        Vous préférez faire le calcul vous-même ? Le
        <router-link
          to="/verifiez-votre-loyer"
          class="inline-link"
        >
          simulateur de loyer
        </router-link>
        vous permet de vérifier votre loyer en quelques secondes.
      </p>
      <p class="coverage-title">
        Villes et territoires couverts :
      </p>
      <ul class="coverage-list">
        <li>Paris</li>
        <li>Lille</li>
        <li>Plaine Commune</li>
        <li>Est Ensemble</li>
        <li>Lyon</li>
        <li>Bordeaux</li>
        <li>Montpellier</li>
        <li>Pays Basque</li>
        <li>Grenoble</li>
      </ul>
      <div class="how-links">
        <router-link to="/methodologie">
          <Button
            type="button"
            class="text-white"
          >
            Plus d'info
          </Button>
        </router-link>
        <router-link
          to="/verifiez-votre-loyer"
          class="how-link"
        >
          Vérifier mon loyer →
        </router-link>
      </div>
    </SectionRightPart>
  </Section>
</template>

<script setup>
import Section from "@/shared/SectionItem.vue";
import SectionRightPart from "@/shared/SectionRightPartItem.vue";
import SectionTitle from "@/shared/SectionTitleItem.vue";
import { Button } from '@/shadcn/ui/button'
</script>

<style lang="scss" scoped>
@use "@/assets/scss/variables.scss" as *;

.infographic {
  display: flex;
  flex-direction: column;
}

iframe {
  width: 100%;
  max-width: 100%;
  aspect-ratio: 16 / 9;
  height: auto;
  border: 0;
  border-radius: 12px;
  display: block;
}

.inline-link {
  color: $yellow;
  font-weight: 600;
  text-decoration: underline;
  text-underline-offset: 2px;

  &:hover {
    color: $darkeryellow;
  }
}

.coverage-title {
  margin-bottom: 0.5rem;
  color: #f7f7f5;
  font-size: 1rem;
  font-weight: 600;
}

.coverage-list {
  display: flex;
  flex-wrap: wrap;
  gap: 8px;
  margin: 0 0 1.5rem;
  padding: 0;
}

.coverage-list li {
  list-style: none;
  margin: 0;
  padding: 4px 12px;
  border: 1px solid rgba(255, 255, 255, 0.1);
  border-radius: 999px;
  background-color: $deepgrey;
  color: #f7f7f5;
  font-size: 0.9375rem;
  line-height: 1.4;
}

.how-links {
  display: flex;
  flex-wrap: wrap;
  align-items: center;
  gap: 16px;
}

.how-link {
  color: $yellow;
  font-size: 1rem;
  font-weight: 600;
  line-height: 1.4;
  text-decoration: none;

  &:hover {
    text-decoration: underline;
  }
}
</style>
