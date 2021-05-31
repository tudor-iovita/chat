<template lang="html">
    <main class="about-content">
        <div v-for="promotion in promotions" :key="promotion.id" :id="`promotion-${promotion.id}`">

            <div class="banner-wrapper">
                <v-img
                    v-if="!$mobileDetect.mobile()"
                    :src="`${envAPI}/images/promotions/${promotion.img}`"
                    aspect-ratio="2"
                ></v-img>

                <img width="100%" v-else :src="`${envAPI}/images/promotions/${promotion.img_mobile}`">
                <div class="headings">
                    <v-container>
                        <v-row>
                            <v-col class="col-md-6">
                                <h2 class="mb-4 heading-title">{{ promotion.translation.name }}</h2>
                                <h2 class="mb-4 heading-subtitle">{{ promotion.translation.description }}</h2>
                            </v-col>
                        </v-row>
                    </v-container>
                </div>
            </div>

                <v-container>
                    <v-row align="center" justify="center">
                        <v-expansion-panels v-if="promotion.translation.body">
                            <v-expansion-panel>

                                <v-expansion-panel-header class="text-center justify-center accordion-title">
                                    {{ trans.General.viewPromoDetails }}
                                    <template v-slot:actions>
                                        <v-icon color="primary">
                                            $expand
                                        </v-icon>
                                    </template>
                                </v-expansion-panel-header>
                                <v-expansion-panel-content>
                                    <div v-html="promotion.translation.body">

                                    </div>
                                </v-expansion-panel-content>
                            </v-expansion-panel>
                        </v-expansion-panels>


                    </v-row>


                </v-container>
            <div class="text-center contact-btns"><br>
                <v-btn class="-full-width" color="secondary" href="#experts-area">{{ trans.HP.hpDiscussLive }}</v-btn>
                <v-btn class="-full-width" color="info" @click="$nuxt.$emit('open-appointment-form')">{{ trans.ContactsAndForms.promosFormSectionBtnText }}</v-btn>
            </div>
        </div>

        <div id="experts-area">
            <experts></experts>
        </div>
        <appointment-form></appointment-form>

    </main>
</template>

<script>

import { mapActions, mapGetters } from 'vuex'
import Experts from "@/components/front/widgets/expertsWidget.vue"
import appointmentForm from "@/components/front/forms/appointmentForm.vue"

export default {
    layout: "default",
    head() {
        return {
            title: this.title,
            meta: [
                {
                    hid: 'description',
                    name: 'description',
                    content: this.description
                }
            ]
        }
    },
    data: () => ({
        title: '',
        description: '',
    }),
    computed: mapGetters({
        services : 'getServices',
        language : 'getLanguage',
        envAPI : 'getEnvAPI',
        promotions : 'getPromotions',
        trans: 'getTranslations'
    }),
    mounted(){
        this.title = this.trans.PageNames.defaultPageSeoTitle
        this.description = this.trans.PageNames.defaultPageSeoDesc
    },
    components: { Experts, appointmentForm }
}
</script>

<style lang="scss">
.v-expansion-panel::before{
    box-shadow: none !important;
}
.v-application--is-ltr .v-expansion-panel-header__icon{
    margin-left: 10px !important;
}
.accordion-title{
    font-size: 20px !important;
    margin-top: 25px;
}

.contact-btns{
    // background-color: $custom_blue;
    color: #FFF;
    padding-bottom: 40px;
}
.v-carousel__item{
    height: auto !important;
}
.v-carousel{
    height: auto !important;
}
.banner-wrapper{
    position: relative;
    display: flex;
    align-items: center;
    justify-content: center;
}
.banner-wrapper .headings{
    position: absolute;
    left: 0px;
    top: 30%;
    width: 100%;
    height: auto;
}
.heading-title{
    margin-bottom: 20px;
    color: #FFF !important;
    font-size: 45px !important;
    font-weight: 700;
    line-height: 1.2;
    letter-spacing: 0.0073529412em !important;
    font-family: "Roboto", sans-serif !important;
}
.heading-subtitle{
    margin-bottom: 50px;
    color: #FFF !important;
    font-size: 22px !important;
    line-height: 1.3;
}
@media (max-width: 991px) {
    .-full-width{
        width: 90%;
        margin-bottom: 9px;
    }
    .banner-wrapper h1{
        top: 40%;
        font-size: 1.2rem !important
    }
    .banner-wrapper .headings{
        position: absolute;
        left: 0px;
        top: 15%;
        width: 100%;
        height: auto;
    }
    .heading-title{
        text-align: center;
        padding: 0;
        margin-bottom: 20px;
        margin-top: 30px;
        color: #FFF !important;
        font-size: 32px !important;
        font-weight: 400;
        line-height: 1.2;
        letter-spacing: 0.0073529412em !important;
        font-family: "Roboto", sans-serif !important;
    }
    .heading-subtitle{
        text-align: center;
        padding: 0 !important;
        margin-bottom: 50px;
        color: #FFF !important;
        font-size: 19px !important;
        padding: 0 20px;
        line-height: 1.2;
    }
}
</style>
