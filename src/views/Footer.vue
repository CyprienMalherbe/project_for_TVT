<script>
import fouleesImg from '../assets/foulees.png'
import toutUnFromageImg from '../assets/tout-un-fromage.png'
import villeDeGailonImg from '../assets/ville-de-gaillon.jpg'

export default {
  name: 'Footer',
  data() {
    return {
      fouleesImg,
      villeDeGailonImg,
      toutUnFromageImg
    }
  }
}
</script>

<template>
  <v-footer color="black">
    <v-container>
      <v-row class="footer-row" align="center" justify="space-between">

        <!-- Section 1: Suivez-nous -->
        <v-col class="footer-col text-left">
          <h4 class="white--text">Suivez-nous</h4>
          <v-btn
            icon
            href="https://www.facebook.com/people/TeamVal-EureTriathlon/100063858311946/"
            target="_blank"
            class="white--text hover-zoom"
          >
            <v-icon>mdi-facebook</v-icon>
          </v-btn>
          <v-btn
            icon
            href="https://www.instagram.com/teamvaleuretriathlon.off/"
            target="_blank"
            class="white--text hover-zoom"
          >
            <v-icon>mdi-instagram</v-icon>
          </v-btn>
        </v-col>

        <!-- Section 2: Partenaires -->
        <v-col class="footer-col text-center">
          <h4 class="white--text mb-3">Nos partenaires</h4>

          <!-- Conteneur Flexbox pour aligner les logos côte à côte -->
          <div class="partners-container">
            <a href="https://foulees.com/-louviers-" target="_blank">
              <v-img
                :src="fouleesImg"
                alt="Partenaire Foulées"
                width="90"
                class="hover-zoom"
                contain
              />
            </a>
            <a href="https://www.facebook.com/toutunfromage27/?locale=fr_FR" target="_blank">
              <v-img
                :src="toutUnFromageImg"
                alt="Tout un fromage"
                width="90"
                class="hover-zoom"
                contain
              />
            </a>
            <a href="https://www.gaillon.fr/" target="_blank">
              <v-img
                :src="villeDeGailonImg"
                alt="Ville de Gaillon"
                width="90"
                class="hover-zoom"
                contain
              />
            </a>
          </div>
        </v-col>

        <!-- Section 3: Droite -->
        <v-col class="footer-col text-right">
          <p class="developped-by">
            Ce site a été développé par Cyprien Malherbe, développeur web
          </p>
        </v-col>

      </v-row>
    </v-container>
  </v-footer>
</template>

<style scoped>
.partners-container {
  display: flex;
  justify-content: center;
  align-items: center;
  gap: 1.5rem; /* Espace entre les logos */
  flex-wrap: wrap; /* Passe à la ligne proprement si l'écran est très petit */
}

.developped-by {
  color: white;
  font-size: xx-small;
}

.hover-zoom {
  transition: transform 0.3s ease, box-shadow 0.3s ease;
  border-radius: 50%;
}

.hover-zoom:hover {
  transform: scale(1.2);
  box-shadow: 0px 4px 12px rgba(255, 255, 255, 0.4);
  border-radius: 50%;
}

/* Responsive mobile */
@media (max-width: 768px) {
  .footer-row {
    flex-direction: column;
    text-align: center;
    gap: 1rem;
  }

  .footer-col {
    text-align: center !important;
    margin-bottom: 0.5rem;
  }

  .developped-by {
    font-size: small;
  }

  .partners-container {
    gap: 1rem;
  }
}
</style>
