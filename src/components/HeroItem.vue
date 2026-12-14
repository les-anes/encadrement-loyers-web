<template>
  <div class="hero-header">
    <div class="hero-heading">
      <h1>
        <div>
          <span
            class="title text-[#fdcd56]"
          >
            Encadrement
          </span>
        </div>
        Vérifiez en un clic si un loyer dépasse les plafonds autorisés à
        <div
          v-if="cities.length"
          class="city-word"
        >
          <span :class="`typing ${cities[currentCity].id}`">
            <span class="uno">{{
              city.slice(0, cities[currentCity].text.length / 3)
            }}</span>
            <span class="dos">{{
              city.slice(
                cities[currentCity].text.length / 3,
                (cities[currentCity].text.length / 3) * 2
              )
            }}</span>
            <span class="tres">{{
              city.slice(
                (cities[currentCity].text.length / 3) * 2,
                cities[currentCity].text.length
              )
            }}</span> </span>|
        </div>
      </h1>
      <h2>
        Notre extension analyse les annonces des principaux sites de location
        et vous indique si le loyer est conforme à la loi.
      </h2>
      <div class="hero-update">
        <span class="hero-update-badge">À jour</span>
        <span>
          Les critères de l'encadrement sont révisés chaque année : nous
          intégrons les arrêtés officiels qui mettent à jour les chiffres.
        </span>
      </div>
      <div class="hero-actions">
        <router-link
          to="/verifiez-votre-loyer"
          class="hero-cta hero-cta-primary"
        >
          Vérifier mon loyer
        </router-link>
        <a
          href="#download"
          class="hero-cta hero-cta-secondary"
        >
          Installer l'extension
        </a>
      </div>
      <p class="hero-note">
        Gratuit et sans collecte de données personnelles.
      </p>
    </div>
  </div>
</template>

<script setup>
import { onBeforeUnmount, ref, watch, toRefs } from 'vue';

const props = defineProps({
  cities: {
    type: [Object],
  },
});

const {
  cities,
} = toRefs(props);

const currentCity = ref(0);
const currentLetter = ref(0);

let interval = null;
const city = ref('');

const writeCity = (speed) => {
  if (!cities.value.length) return
  interval = setInterval(() => {
    city.value += cities.value[currentCity.value].text[currentLetter.value];
    currentLetter.value += 1;

    if (currentLetter.value > 2) {
      if (interval) clearInterval(interval);
      writeCity(150);
    }

    if (cities.value[currentCity.value].text.length < currentLetter.value) {
      if (interval) clearInterval(interval);
      setTimeout(() => {
        currentLetter.value = 0;
        currentCity.value = (currentCity.value + 1) % cities.value.length;
        city.value = "";
        writeCity(400);
      }, 500);
    }
  }, speed);
}

watch(
  () => cities.value,
  () => writeCity(250),
);

onBeforeUnmount(() => {
  if (interval) clearInterval(interval);
});
</script>

<style lang="scss" scoped>
@use "@/assets/scss/variables.scss" as *;

.hero-heading {
  max-width: $mobileSize;
  width: 100%;
}
.hero-heading h1 {
  font-weight: 700;
  font-style: normal;
  font-size: 3.875rem;
  color: #fff;
  letter-spacing: -0.5px;
  line-height: 78px;
  margin-bottom: 24px;
}

.hero-heading h2 {
  font-weight: 500;
  font-style: normal;
  font-size: 1.375rem;
  color: $lightgrey;
  letter-spacing: -0.02px;
  line-height: 32px;
}

.hero-update {
  display: inline-flex;
  align-items: center;
  flex-wrap: wrap;
  gap: 10px;
  max-width: 100%;
  box-sizing: border-box;
  margin-top: 24px;
  padding: 8px 14px;
  border: 1px solid rgba($yellow, 0.45);
  border-radius: 12px;
  background-color: rgba($yellow, 0.08);
  color: #f7f7f5;
  font-size: 1rem;
  line-height: 1.5;
}

.hero-update-badge {
  padding: 2px 8px;
  border-radius: 999px;
  background-color: $yellow;
  color: $deepblack;
  font-weight: 700;
  font-size: 0.75rem;
  letter-spacing: 0.04em;
  text-transform: uppercase;
}

.hero-actions {
  display: flex;
  flex-wrap: wrap;
  gap: 12px;
  margin-top: 24px;
}

.hero-cta {
  display: inline-flex;
  align-items: center;
  justify-content: center;
  min-height: 48px;
  padding: 0 22px;
  border-radius: 10px;
  font-size: 1rem;
  font-weight: 600;
  line-height: 1.2;
  text-decoration: none;
  transition: background-color 0.2s ease, border-color 0.2s ease, color 0.2s ease;
}

.hero-cta-primary {
  background-color: $yellow;
  color: $deepblack;

  &:hover {
    background-color: $darkeryellow;
  }
}

.hero-cta-secondary {
  border: 1px solid rgba(255, 255, 255, 0.25);
  color: #fff;

  &:hover {
    background-color: rgba(255, 255, 255, 0.08);
  }
}

.hero-note {
  margin: 14px 0 0;
  color: $lightgrey;
  font-size: 0.9375rem;
  line-height: 1.5;
}

@media screen and (max-width: $mobileSize) {
  .hero-heading h1 {
    font-size: 2.5rem;
    line-height: 48px;
  }

  .hero-heading h2 {
    font-size: 1.125rem;
    line-height: 28px;
  }

  .hero-update {
    font-size: 0.9375rem;
  }

  .hero-actions {
    flex-direction: column;
  }

  .hero-cta {
    width: 100%;
  }
}

@media screen and (max-width: 360px) {
  .hero-heading h1 {
    font-size: 1.875rem;
    line-height: 38px;
  }
}

.city-word .typing.paris {
  > span.uno {
    color: #26a1ff;
  }

  > span.tres {
    color: #ffaca6;
  }
}

.city-word .typing.lille {
  > .uno {
    color: #e01e13;
  }

  > .tres {
    color: #e01e13;
  }
}

.city-word .typing.plaineCommune {
  > .uno {
    color: #71c828;
  }

  > .dos {
    -webkit-text-stroke: 2px white;
    color: black;
  }

  > .tres {
    color: #71c828;
  }
}

.city-word .typing.estEnsemble {
  > .uno {
    color: #d0033b;
  }

  > .dos {
    -webkit-text-stroke: 2px white;
    color: black;
  }

  > .tres {
    color: #d0033b;
  }
}

.city-word .typing.montpellier {
  > .uno {
    color: #eb590c;
  }

  > .dos {
    color: #b2c909;
  }

  > .tres {
    color: #973f93;
  }
}

.city-word .typing.bordeaux {
  > .uno {
    color: #d30039;
  }

  > .tres {
    color: #004b9d;
  }
}

.city-word .typing.lyon {
  > .uno {
    color: #2a56d8;
  }

  > .tres {
    color: #d82525;
  }
}

.city-word .typing.paysBasque {
  > .uno {
    color: #D52B1E;
  }

  > .tres {
    color: #009B48;
  }
}

.city-word .typing.grenoble {
  > .uno {
    color: #165d7f;
  }

  > .tres {
    color: #165d7f;
  }
}

.title {
  display: inline-block;
  text-decoration: none;

  &::after {
    content: "";
    position: relative;
    background-color: $yellow;
    width: 100%;
    height: 4px;
    left: 0;
    display: flow-root;
  }
}
</style>
