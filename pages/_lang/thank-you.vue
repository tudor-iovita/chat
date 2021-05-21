<template>
    <main class="thank-you-area">
        <v-container class="text-center">
            <v-row>
                <v-col v-if="order">
                    <h2>Thank you for your order #{{ order._id }}</h2>
                </v-col>
            </v-row>
            <v-row>
                <v-col v-if="order">
                    <h3>Your Order:</h3>
                </v-col>
            </v-row>
            <v-divider></v-divider>
            <v-row v-if="orderServices">
                    <v-list-item two-line v-for="(service, index) in orderServices" :key="index">
                        <v-list-item-content>
                            <v-list-item-title>
                                <strong>#{{ index + 1 }}</strong>
                                {{ service.service.translation.name }}
                            </v-list-item-title>
                            <v-list-item-subtitle>
                                <strong>Qty:</strong> {{ service.qty }} |
                                <strong>Price:</strong> {{ service.service.price }} EUR
                            </v-list-item-subtitle>
                        </v-list-item-content>
                    </v-list-item>
            </v-row>
            <v-row>
                <v-col v-if="order">
                   <strong> Amount : {{ order.amount }} EUR</strong>
                </v-col>
            </v-row>
            <v-row>
                <v-col><br>
                    <v-btn color="primary" :to="`/${language.lang}/`">
                        <v-icon>mdi-home</v-icon>
                        go back home
                    </v-btn>
                </v-col>
                <v-col><br>
                    <v-btn color="primary" :to="`/${language.lang}/account/orders`">
                        <v-icon>mdi-format-list-bulleted</v-icon>
                        go to history orders
                    </v-btn>
                </v-col>
            </v-row>
        </v-container>
    </main>
</template>

<script>
import { mapGetters } from 'vuex'
import cartApi from '@/api/cartApi'

export default {
    data() {
        return {
            order: null,
            orderServices: null
        }
    },
    computed: mapGetters({
        language: 'getLanguage',
        allServices: 'getAllServices'
    }),
    mounted() {
        const orderId = this.$route.query.order
        cartApi.getOrder(orderId, response => {
            this.order = response
            this.getOrderServices()
        })
    },
    methods: {
        getOrderServices() {
            this.orderServices = this.order.services.map(item => {
                const arr = {
                    id: item._id,
                    qty: item.qty,
                    service: '',
                }
                arr.service = this.allServices.find(service => service.id == item.serviceId)
                return arr
            })
        }
    }
}
</script>

<style scoped>
.thank-you-area {
    min-height: 500px;
    margin-top: 150px;
}
</style>