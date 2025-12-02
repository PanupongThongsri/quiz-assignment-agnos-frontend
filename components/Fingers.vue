<template>
    <div class="bg-object">
        <v-img src="/image/default-finger.png" class="hand-image"></v-img>

        <v-img v-if="activeGroup === 'dip'" src="/image/dip-highlight.png" class="overlay"></v-img>
        <v-img v-if="activeGroup === 'dip'" src="/image/dip-active.png" class="overlay"></v-img>

        <v-img v-if="activeGroup === 'pip'" src="/image/pip-highlight.png" class="overlay"></v-img>
        <v-img v-if="activeGroup === 'pip'" src="/image/pip-active.png" class="overlay"></v-img>

        <v-img v-if="activeGroup === 'mcp'" src="/image/mcp-highlight.png" class="overlay"></v-img>
        <v-img v-if="activeGroup === 'mcp'" src="/image/mcp-active.png" class="overlay"></v-img>

        <template v-if="activeGroup === 'all'">
            <v-img src="/image/others-highlight.png" class="overlay"></v-img>
            <v-img src="/image/dip-highlight.png" class="overlay"></v-img>
            <v-img src="/image/pip-highlight.png" class="overlay"></v-img>
            <v-img src="/image/mcp-highlight.png" class="overlay"></v-img>
        </template>

        <div v-for="(dot, index) in dots" :key="index" class="dot" :style="{ top: dot.top, left: dot.left }"
            @mouseenter="activeGroup = dot.group" @mouseleave="activeGroup = null"
            @touchstart.prevent="activeGroup = dot.group" @touchend.prevent="activeGroup = null">
        </div>

        <div class="other-area" @mouseenter="activeGroup = 'all'" @mouseleave="activeGroup = null"
            @touchstart.prevent="activeGroup = 'all'" @touchend.prevent="activeGroup = null">
        </div>

    </div>
</template>

<script>
export default {
    name: "FingerComponentPage",
    props: {
        dots: {
            type: Array,
            required: true
        },
    },
    data() {
        return {
            activeGroup: null,
        };
    },

    methods: {}
};

</script>

<style>
.hand-wrapper {
    position: relative;
    width: 530px;
    max-width: 100%;
    margin: 0 auto;
    aspect-ratio: 460 / 680;
}

.hand-image {
    width: 100%;
    pointer-events: none;
}

.overlay {
    position: absolute;
    top: 0;
    left: 0;
    width: 100%;
}

.dot {
    position: absolute;
    width: 6%;
    aspect-ratio: 1 / 1;
    border-radius: 50%;
    cursor: pointer;
    /* border: 2px solid red; */
}

.other-area {
    position: absolute;
    bottom: 21.2%;
    left: 14%;
    width: 69%;
    height: 52px;
    border-radius: 30px;
    /* border: 2px solid #31c500; */
    cursor: pointer;
}

@media screen and (min-width: 390px) and (max-width: 520px){
    .other-area{
        width: 69.4%;
        /* border: 2px solid #c50000; */
        height: 37px;
    }
}
@media (max-width: 389px){
    .other-area{
        width: 69.4%;
        /* border: 2px solid #c50000; */
        height: 32px;
    }
}
</style>