<template lang="html">
    <main class="about-content">
        <div class="container">
            <div v-html="page.translation.body" v-if="page"></div>
        </div>
        <chatBot :title="chatBotMessage" v-if="chatBotMessage"/>
    </main>
</template>

<script>

import { mapActions, mapGetters } from 'vuex'
import chatBot from '@/components/chat-module/chat-bot/chatBot'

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
        chatBotMessage: null,
        title: null,
        description: '',
        page: null
    }),
    watch: {
        async pages() {
            this.page = await this.pages.find(page => page.alias === this.$route.params.page)
        }
    },
    async mounted(){
        this.page = await this.pages.find(page => page.alias === this.$route.params.page)
        if (Object.keys(this.page).length === 0) {
            this.$router.push("/")
        }
        this.chatBotMessage = this.trans.General.botMessageTemplateHP
        this.title = this.page.translation.seo_title || this.trans.PageNames.defaultPageSeoTitle,
        this.description = this.page.translation.seo_description || this.trans.PageNames.defaultPageSeoDesc

        this.setPageName(this.title)
    },
    computed: mapGetters({
        pages: 'getPages',
        trans: 'getTranslations',
    }),
    methods: {
        ...mapActions({
            setPageName: 'setPageName'
        })
    },
    components: {
        chatBot
    }
}
</script>
