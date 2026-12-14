<template>
  <Page2Wrapper :is-mounted="isMounted">
    <article class="doc-content">
      <h1>Méthodologie</h1>
      <p class="lead">
        Nous estimons le loyer maximal autorisé en nous basant sur plusieurs
        informations extraites de l'annonce.
      </p>

      <section>
        <h2>Ce que fait l'extension</h2>
        <p>
          L'extension est disponible gratuitement sur Chrome et Firefox. Elle
          analyse les annonces des principaux sites de location et affiche
          directement le prix maximum autorisé ainsi que la conformité du loyer
          demandé.
        </p>
        <p>
          Vous pouvez aussi utiliser le
          <router-link to="/verifiez-votre-loyer">simulateur de loyer</router-link>
          pour faire le calcul vous-même.
        </p>
      </section>

      <section>
        <h2>Informations utilisées</h2>
        <p>
          Pour estimer le loyer maximal autorisé, nous utilisons :
        </p>
        <ul>
          <li>Adresse</li>
          <li>Nombre de pièces</li>
          <li>Meublé ou non</li>
          <li>Année de construction</li>
          <li>Surface</li>
        </ul>
      </section>

      <section>
        <h2>Adresse</h2>
        <p>
          Lorsque l'adresse complète est disponible (numéro et nom de rue), nous
          l'utilisons pour affiner l'estimation.
        </p>
        <p>
          Si ce n'est pas le cas, nous faisons l'estimation la plus précise
          possible à partir des éléments disponibles : code postal, stations de
          métro proches ou nom du quartier.
        </p>
      </section>

      <section>
        <h2>Année de construction</h2>
        <p>
          Si l'année de construction n'est pas indiquée dans l'annonce, elle
          peut être retrouvée si l'adresse complète du logement est connue.
        </p>
      </section>

      <Carousel />

      <section>
        <h2>Principe général</h2>
        <p>
          Nos estimations sont toujours arrondies à la hausse, afin de fournir
          une fourchette maximale réaliste. Cela garantit une estimation juste,
          mais toujours en faveur du bailleur.
        </p>
        <p>
          Lorsqu'une annonce ne fournit que le code postal, nous nous basons sur
          le quartier le plus cher de l'arrondissement pour effectuer le calcul.
          L'estimation pourra ensuite être revue à la baisse dès que l'adresse
          exacte est connue.
        </p>
      </section>

      <section>
        <h2>Mise à jour des plafonds</h2>
        <p>
          Les critères de l'encadrement sont révisés chaque année : nous
          intégrons les arrêtés officiels qui mettent à jour les chiffres.
        </p>
        <h3>Villes et territoires couverts</h3>
        <ul class="pill-list">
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
      </section>

      <section>
        <h2>Conclusion</h2>
        <img
          src="@/assets/images/infographie_encadrement.png"
          alt="Infographie sur le fonctionnement de l'extension"
        >
      </section>

      <div class="content-actions">
        <router-link to="/verifiez-votre-loyer">
          <Button
            type="button"
            class="text-white"
          >
            Vérifier mon loyer
          </Button>
        </router-link>
        <router-link to="/justification">
          <Button
            type="button"
            class="text-white"
          >
            Complément de loyer
          </Button>
        </router-link>
      </div>
    </article>

    <div @click="isMounted = false">
      <FixedButton aria-label="Retour à l'accueil">
        <StrokeIcon
          :width="'18px'"
          :height="'18px'"
        />
      </FixedButton>
    </div>
  </Page2Wrapper>
</template>	

<script setup>
  import StrokeIcon from "@/icons/StrokeIcon.vue";
  import Page2Wrapper from "@/shared/Page2Wrapper.vue";
  import Carousel from "@/components/CarouselItem.vue";
  import FixedButton from "@/shared/FixedButton.vue";
  import { Button } from "@/shadcn/ui/button";
  import { onMounted, ref } from "vue";

  const isMounted = ref(false);

  onMounted(() => {
    isMounted.value = true;
  })
</script>

<style lang="scss" scoped>
@use "@/assets/scss/variables.scss" as *;

.pill-list {
  display: flex;
  flex-wrap: wrap;
  gap: 8px;
  margin: 0 0 1.25rem;
  padding: 0;

  li {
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
}
</style>
