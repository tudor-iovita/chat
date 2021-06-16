<template>
    <main class="margin-top">
        <v-container>
            <v-alert prominent type="error" v-if="error">
                <v-row align="center">
                    <v-col class="grow">
                        There is some login errro. Try again!
                    </v-col>
                    <v-col class="shrink">
                        <v-btn to="/">go home</v-btn>
                    </v-col>
                </v-row>
            </v-alert>
        </v-container>
    </main>
</template>

<script>

import {mapActions, mapGetters} from "vuex"
import userApi from '@/api/userApi'

export default {
    data(){
        return {
            userHash: null,
            error: false,
        }
    },
    computed: mapGetters({
        user: 'chat/getUser',
    }),
    mounted() {
        this.userHash = this.$route.query.user
        if (!this.userHash) {
            this.error = true
        }else{
            userApi.socialLogin(this.userHash, response => {
                response.guestId = this.user._id
                console.log(response);
                userApi.chechSocialUserLogin(response, async data => {
                    await this.$auth.loginWith('local', {
                        data: {
                            email: data.email,
                            password: atob(data.hash),
                            type: 'client',
                            cookie: this.user.cookies[0]
                        }
                    })
                    this.$socket.emit('userJoin', this.$auth.user._id)
                    this.$router.push('/')
                })
            }, error => {
                this.error = true
            })
        }
        console.log(this.userHash);
    },
}
</script>

<style lang="css" scoped>
.margin-top{
    /* min-height: 100vh; */
    margin-top: 150px;
}
</style>
