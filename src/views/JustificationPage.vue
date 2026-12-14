<template>
  <Page2Wrapper :is-mounted="isMounted">
    <article class="doc-content">
      <h1>Complément de loyer</h1>
      <p class="lead">
        Bien que très limité, il est techniquement possible de dépasser
        l'encadrement des loyers de manière légale.
      </p>

      <section>
        <h2>Ce que dit la jurisprudence</h2>
        <p>
          La DRIHL a fait état de trois décisions du Tribunal judiciaire de
          Paris sur le complément de loyer :
        </p>

        <ul>
          <li>
            <strong>Tribunal judiciaire de Paris, n°11-20-004058 du 2 décembre 2020 et n°11-20-010096 du 15 février 2021 :</strong>
            la location doit présenter une particularité telle que l'on pourrait
            considérer qu'elle se situe dans un cadre d'exception (vue
            remarquable) et/ou avec des équipements très spécifiques ou de grand
            standing la distinguant de tous les appartements de la même
            catégorie dans le même secteur.
          </li>
          <li>
            <strong>Tribunal judiciaire de Paris, RG n°11-21-001291 du 7 mai 2021 :</strong>
          </li>
        </ul>

        <div class="criteria-grid">
          <div class="criteria-card positive">
            <h3>Caractéristiques pouvant être déterminantes</h3>
            <ul>
              <li>une terrasse ou jardin</li>
              <li>une hauteur sous plafond de plus de 3,3 m</li>
              <li>une vue exceptionnelle sur un monument</li>
              <li>des équipements luxueux</li>
            </ul>
          </div>
          <div class="criteria-card negative">
            <h3>Caractéristiques ne pouvant pas être déterminantes</h3>
            <ul>
              <li>un balcon filant</li>
              <li>une exposition ensoleillée</li>
              <li>des travaux de rénovation voire de réfection</li>
              <li>une cuisine équipée</li>
              <li>la proximité des transports en commun</li>
            </ul>
          </div>
        </div>

        <ul>
          <li>
            <a
              href="https://jurislogement.org/la-justification-obligatoire-des-complements-de-loyer/"
              target="_blank"
              rel="noopener noreferrer"
            >Tribunal judiciaire de Paris, <strong>Jugement du 6 juin 2024, n° 24/02431</strong> :</a>
            les éléments tels que cuisine aménagée, double vitrage, parquet ou
            cave, ne caractérisent pas un confort exceptionnel en comparaison
            avec des logements similaires en location dans le secteur. Aussi la
            vue dégagée sur un boulevard présente un avantage au regard de
            logements situés sur cour, mais n'a aucun caractère exceptionnel au
            sens de l'article 140 de la loi du 23 novembre 2018.
          </li>
        </ul>
        <p>
          <strong>Ces décisions constituent un début de jurisprudence de première instance et il faudrait, pour les consolider, quelques décisions d'appel.</strong>
        </p>
      </section>

      <section>
        <h2>Cas où le complément de loyer est interdit</h2>
        <p>
          Par ailleurs, selon la <strong>loi n°2022-1158 du 16 août 2022</strong>
          portant mesure d'urgence pour la protection du pouvoir d'achat, apporte
          des précisions via <strong>son article 13 amendant l'article 140 de la loi ELAN.</strong>
        </p>
        <p>
          L'article indique que le complément de loyer n'est pas applicable si
          le logement présente l'une des caractéristiques suivantes :
        </p>
        <ul>
          <li>des sanitaires sur le palier</li>
          <li>des signes d'humidité sur certains murs</li>
          <li>un niveau de performance énergétique de classe F ou de classe G au sens de l'article L. 173-1-1 du code de la construction et de l'habitation</li>
          <li>des fenêtres laissant anormalement passer l'air hors grille de ventilation</li>
          <li>un vis-à-vis à moins de dix mètres</li>
          <li>des infiltrations ou des inondations provenant de l'extérieur du logement</li>
          <li>des problèmes d'évacuation d'eau au cours des trois derniers mois</li>
          <li>une installation électrique dégradée</li>
          <li>une mauvaise exposition de la pièce principale</li>
        </ul>
        <p>
          Source :
          <a
            href="https://www.legifrance.gouv.fr/jorf/article_jo/JORFARTI000046186753#:~:text=Article%2013%20%2D%20LOI%20n%C2%B0,'achat%20(1)%20%2D%20L%C3%A9gifrance"
            target="_blank"
            rel="noopener noreferrer"
          >legifrance.gouv.fr</a>
        </p>
        <p>
          <strong>Certains de ces critères nécessiteront probablement de la jurisprudence qui viendra préciser leur degré d'appréciation.</strong>
        </p>
        <p>
          <a
            href="https://immobilier.lefigaro.fr/article/la-loi-se-durcit-autour-de-l-encadrement-des-loyers_f53afd86-0c23-11ed-b3fc-252e8fc48bdd/"
            target="_blank"
            rel="noopener noreferrer"
          >Article intéressant</a>
        </p>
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
        <router-link to="/methodologie">
          <Button
            type="button"
            class="text-white"
          >
            Méthodologie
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
  import FixedButton from "@/shared/FixedButton.vue";
  import Page2Wrapper from "@/shared/Page2Wrapper.vue";
  import { Button } from "@/shadcn/ui/button";
  import { onMounted, ref } from "vue";

  const isMounted = ref(false);

  onMounted(() => {
    isMounted.value = true;
  })
</script>

<style lang="scss" scoped>
@use "@/assets/scss/variables.scss" as *;

.criteria-grid {
  display: grid;
  grid-template-columns: repeat(2, minmax(0, 1fr));
  gap: 1rem;
  margin: 1rem 0 1.5rem;
}

.criteria-card {
  padding: 1rem 1.25rem;
  border: 1px solid rgba(255, 255, 255, 0.12);
  border-radius: 12px;
  background-color: $darkerdeepgrey;

  h3 {
    margin: 0 0 0.5rem;
    color: #f7f7f5;
    font-size: 1.05rem;
    line-height: 1.35;
  }

  ul {
    margin: 0;
  }

  li {
    margin-bottom: 0.35rem;
    font-size: 0.95rem;
    line-height: 1.55;
  }

  &.positive {
    border-color: rgba($yellow, 0.45);
  }
}

@media screen and (max-width: $mobileSize) {
  .criteria-grid {
    grid-template-columns: 1fr;
  }
}
</style>
