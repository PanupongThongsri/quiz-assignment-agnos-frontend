<template>
    <div class="pa-5">
        <v-btn @click="goBack" depressed color="primary" small elevation="2" style="font-size: 12px;">
            <v-icon left>mdi-arrow-left-bold-circle-outline</v-icon>
            ย้อนกลับ
        </v-btn>
    
        <div class="hand-wrapper mt-10">
            <Abdomens :dots="dots" />
        </div>
    </div>
</template>

<script>
import Abdomens from '../../components/Abdomens.vue';
export default {
    name: "AbdomenPage",
    components: {
        Abdomens
    },
    data() {
        return {
            dots: [
                { top: "34.7%", left: "34%", group: "ruq" },
                { top: "29%", left: "44%", group: "epigastrium" },
                { top: "34.7%", left: "53.9%", group: "luq" },

                { top: "39%", left: "43.9%", group: "umbilicus" },

                { top: "43.8%", left: "33.2%", group: "rlq" },
                { top: "47.9%", left: "43.9%", group: "suprapubic" },
                { top: "43.8%", left: "54.5%", group: "llq" },
            ]
        };
    },

    methods: {
        goBack() {
            this.$router.push("/");
        }
    }
};

</script>