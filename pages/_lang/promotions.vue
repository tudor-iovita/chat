<template lang="html">
    <main class="about-content">
        <div v-for="promotion in promotions" :key="promotion.id" :id="`${promotion.alias}`">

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
                                <v-btn
                                    color="secondary"
                                    @click="$nuxt.$emit('open-appointment-form')"
                                >{{ promotion.translation.btn_text }}</v-btn>
                            </v-col>
                        </v-row>
                    </v-container>
                </div>
            </div>
            <v-container class="text-center">
                <v-row align="center" justify="center">
                    <h4 class="uppercase-title">{{ trans.General.viewPromoDetails }}</h4>
                </v-row>
                <div v-for="(section, index) in promotion.promo_sections" :key="index">
                    <v-row v-if="index % 2 == 0" align="center" justify="center">
                        <v-col cols="12" md="4" sm="12" xs="12">
                            <img class="promo-section-image" :src="`${envAPI}/images/promotions/${section.image}`" alt="">
                        </v-col>
                        <v-col cols="12" md="8" sm="12" xs="12" class="container-section" v-html="section.translation.body"></v-col>
                    </v-row>
                    <v-row v-else align="center" justify="center">
                        <v-col cols="12" md="8" sm="12" xs="12" class="container-section" v-html="section.translation.body"></v-col>
                        <v-col cols="12" md="4" sm="12" xs="12">
                            <img class="promo-section-image" :src="`${envAPI}/images/promotions/${section.image}`" alt="">
                        </v-col>
                    </v-row>
                </div>
                <v-row align="center" justify="center">
                    <v-col cols="12" md="8" sm="12" xs="12">
                        <h4 class="minifed-title">
                            <!-- VĂ INTERESEAZĂ ACEST SERVICIU? LĂSAȚI CONTACTELE DVS. MAI JOS ȘI VĂ CONTACTĂM IMEDIAT: -->
                            {{ trans.General.contactYouMessage }}
                        </h4>
                    </v-col>
                </v-row>
                <v-form
                    :ref="`feedBackForm_${promotion.id}`"
                    v-model="form.valid"
                    lazy-validation
                    >
                    <v-row align="center" justify="center" class="feed-back-promo">
                        <v-col cols="12" sm="6" md="3">
                            <v-text-field
                                label="Full Name"
                                outlined
                                v-model="form.name"
                                :rules="nameRules"
                            ></v-text-field>
                        </v-col>
                        <v-col cols="12" sm="6" md="3">
                            <v-text-field
                                type="number"
                                label="Phone"
                                outlined
                                v-model="form.phone"
                                :rules="phoneRules"
                            ></v-text-field>
                        </v-col>
                        <v-col cols="12" class="btn-promo-area">
                            <v-btn color="primary" width="300" @click="submitFeedback(promotion)">
                                {{ trans.General.freeConsultationMsg }}
                            </v-btn>
                        </v-col>
                        <v-col cols="12" class="phone-promo-area">
                            <span>sau</span>
                        </v-col>
                        <v-col cols="12" class="bottom-spacer">
                            <v-btn color="secondary" width="300" to="tel:+40746150435" @click="submitFeedback(promotion)">
                                {{ trans.General.callNow }}
                            </v-btn>
                        </v-col>
                    </v-row>
                </v-form>
            </v-container>
                <!-- <v-container>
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
                </v-container> -->
            <!-- <div class="text-center contact-btns"><br>
                <v-btn class="-full-width" color="secondary" href="#experts-area">{{ trans.HP.hpDiscussLive }}</v-btn>
                <v-btn class="-full-width" color="info" @click="$nuxt.$emit('open-appointment-form')">{{ trans.ContactsAndForms.promosFormSectionBtnText }}</v-btn>
            </div> -->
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
import userApi from '@/api/userApi'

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
        form: {
            valid: false,
            name: '',
            phone: '',
        },
        nameRules: [
            v => !!v || 'Name is required',
        ],
        phoneRules: [
            v => !!v || 'Phone is required',
        ],
    }),
    computed: mapGetters({
        services : 'getServices',
        language : 'getLanguage',
        envAPI : 'getEnvAPI',
        promotions : 'getPromotions',
        trans: 'getTranslations',
        user: 'chat/getUser',
    }),
    mounted(){
        this.title = this.trans.PageNames.defaultPageSeoTitle
        this.description = this.trans.PageNames.defaultPageSeoDesc
    },
    methods: {
        submitFeedback(promotion) {
            const ref = 'feedBackForm_' + promotion.id
            if (this.$refs.[ref][0].validate()) {
                this.form.guestId = this.user._id
                this.form.trigger = "Promotion: " + promotion.translation.name
                userApi.bookUser(this.form, async response => {
                    this.form.name = ''
                    this.form.phone = ''
                    this.$refs.[ref][0].reset()
                })
            }
        }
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
.uppercase-title{
    text-transform: uppercase;
    margin: 20px 0;
    font-size: 1.5rem;
}
.promo-section-image{
    width: 100%;
}
.minifed-title{
    text-transform: uppercase;
    font-size: 20px;
}
.feed-back-promo{
    margin-top: 30px;
    .btn-promo-area{
        margin-top: -15px;
    }
    .phone-promo-area{
        padding: 0 !important;
        span{
            display: block;
            padding: 0;
            font-weight: bold;
        }
        p{
            font-size: 1.2rem;
            a{
                font-weight: bold;
                text-decoration: none;
            }
        }
    }
}
.bottom-spacer{
    margin-bottom: 30px;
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
.container-section{
    text-align: left;
    padding-left: 24px;
    ul{
        margin-left: 30px;
    }
    p strong{
        font-size: 18px;
    }
}
</style>
