<template>
    <div class="pa-5">
        <v-btn @click="goBack" depressed color="primary" small elevation="2" style="font-size: 12px;">
            <v-icon left>mdi-arrow-left-bold-circle-outline</v-icon>
            ย้อนกลับ
        </v-btn>

        <div class="hand-wrapper mt-10">
            <Fingers :dots="dots" />
        </div>
    </div>
</template>

<script>
import Fingers from '../../components/Fingers.vue';
export default {
    name: "FingerPage",
    components: {
        Fingers
    },
    data() {
        return {
            dots: [
                { top: "18.5%", left: "21%", group: "dip" },
                { top: "10%", left: "33%", group: "dip" },
                { top: "6.4%", left: "43.5%", group: "dip" },
                { top: "8.4%", left: "55.7%", group: "dip" },

                { top: "24.5%", left: "24%", group: "pip" },
                { top: "18.3%", left: "34%", group: "pip" },
                { top: "15.4%", left: "44.5%", group: "pip" },
                { top: "16.5%", left: "55.7%", group: "pip" },
                { top: "32.3%", left: "76.7%", group: "pip" },

                { top: "32%", left: "28.5%", group: "mcp" },
                { top: "29.5%", left: "37%", group: "mcp" },
                { top: "27.7%", left: "45.6%", group: "mcp" },
                { top: "27.8%", left: "55%", group: "mcp" },
                { top: "41.6%", left: "69%", group: "mcp" },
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