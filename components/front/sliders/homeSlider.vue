<template lang="html">
    <div class="banner">
        <slick
              v-if="!$mobileDetect.mobile()"
              ref="slick"
              :options="slickOptions"
              >
              <a href="#" class="slick--wrapp" v-for="(promotion, i) in promotions">
                  <div class="fill-height-home-slider">
                      <v-container>
                          <v-row
                              class="fill-height-home-slider"
                              align="center"
                              >
                              <v-col class="col-md-6">
                                  <div class="c-title">
                                      {{ promotion.translation.name }}
                                  </div>
                                  <div class="subtitle">
                                      {{ promotion.translation.description }}
                                  </div>
                                  <v-btn
                                      color="secondary"
                                      :to="`/${language.lang}/promotions#${promotion.alias}`"
                                  >{{ promotion.translation.btn_text }}</v-btn>
                              </v-col>
                          </v-row>
                      </v-container>
                  </div>
                  <img :src="`${envAPI}/images/promotions/${promotion.img}`" alt="">
              </a>
        </slick>

        <slick
              v-else
              ref="slick"
              :options="slickOptions"
              >
              <a href="#"  class="slick--wrapp" v-for="(promotion, i) in promotions">
                  <div class="fill-height-home-slider">
                      <v-row
                          class="fill-height-home-slider">
                          <v-col md12 class="text-center mobile-headding-area">
                              <div class="c-title">
                                  {{ promotion.translation.name }}
                              </div>
                              <div class="subtitle">
                                  {{ promotion.translation.description }}
                              </div>
                              <v-btn
                                  color="secondary"
                                  :to="`/${language.lang}/promotions#${promotion.alias}`"
                              >{{ promotion.translation.btn_text }}</v-btn>
                          </v-col>
                      </v-row>
                  </div>
                  <img :src="`${envAPI}/images/promotions/${promotion.img_mobile}`" alt="">
              </a>
        </slick>

    </div>
</template>

<script>

import 'slick-carousel/slick/slick.css';
import { mapActions, mapGetters } from 'vuex'
import Slick from 'vue-slick'

export default {
    data() {
        return {
            slickOptions: {
                slidesToShow: 1,
                arrows: false,
                dots: true,
            },
        };
    },
    computed: mapGetters({
        promotions : 'getPromotions',
        trans: 'getTranslations',
        envAPI: 'getEnvAPI',
        language: 'getLanguage',
    }),
    components: {
        Slick
    },
}
</script>

<style lang="css">
.slick-slide img{
    width: 100%;
}
.fill-height-home-slider{
    position: absolute;
    top: 0;
    width: 100%;
    height: 100%;
}
.slick--wrapp{
    position: relative;
}
.slick-list{
    /* text-align: center; */
}
.slick-dots{
    text-align: center;
    list-style: none;
    background: rgba(0,0,0,.3);
    padding: 18px;
    padding-top: 10px;
    position: absolute;
    width: 100%;
    bottom: 0px;
}
.slick-dots li{
    display: inline-block;
    font-size: 0;
    color: trasparent;
    width: 18px;
    height: 18px;
    border-radius: 50%;
    background-color: #DDD;
    margin: 0 5px;
}
.slick-active{
    background-color: #FFF !important;
}
.c-title{
    margin-bottom: 20px;
    color: #FFF !important;
    font-size: 40px !important;
    font-weight: 700;
    line-height: 1.2;
    letter-spacing: 0.0073529412em !important;
    font-family: "Roboto", sans-serif !important;
}
.subtitle{
    margin-bottom: 20px;
    color: #FFF !important;
    font-size: 22px !important;
    line-height: 1.3;
}
@media (max-width: 1281px) {
    .fill-height-home-slider{
        top: 20px;
    }
    .mobile-headding-area{
        margin-left: 25px;
    }
    .c-title{
        padding: 0;
        margin-bottom: 20px;
        margin-top: 30px;
        color: #FFF !important;
        font-size: 27px !important;
        font-weight: 400;
        line-height: 1.2;
        letter-spacing: 0.0073529412em !important;
        font-family: "Roboto", sans-serif !important;
    }
    .subtitle{
        padding: 0 !important;
        margin-bottom: 20px;
        color: #FFF !important;
        font-size: 19px !important;
        padding: 0 20px;
        line-height: 1.2;
    }
    .slick-slide img{
        max-height: 65vh;
    }
}
</style>
