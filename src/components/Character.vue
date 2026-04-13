<template>
  <div class="character">
    <img style="position: relative;" src="../assets/base.png" alt="base" />

    <div v-if="ears === 1">
      <img style="position: absolute; z-index:1; left:320px; top:0;" src="../assets/1.png" alt="ears1" />
    </div>
    <div v-else-if="ears === 2">
      <img style="position: absolute; z-index:1; left:320px; top:0;" src="../assets/2.png" alt="ears2" />
    </div>
    <div v-else-if="ears === 3">
      <img style="position: absolute; z-index:1; left:320px; top:0;" src="../assets/3.png" alt="ears3" />
    </div>
    <div v-else-if="ears === 4">
      <img style="position: absolute; z-index:1; left:320px; top:0;" src="../assets/4.png" alt="ears4" />
    </div>

    <div v-if="hair === 1">
      <img style="position: absolute; z-index:2; left:320px; top:0;" src="../assets/h1.png" alt="hair1" />
    </div>
    <div v-else-if="hair === 2">
      <img style="position: absolute; z-index:2; left:320px; top:0;" src="../assets/h2.png" alt="hair2" />
    </div>
    <div v-else-if="hair === 3">
      <img style="position: absolute; z-index:2; left:320px; top:0;" src="../assets/h3.png" alt="hair3" />
    </div>
    <div v-else-if="hair === 4">
      <img style="position: absolute; z-index:2; left:320px; top:0;" src="../assets/h4.png" alt="hair4" />
    </div>

    <div v-if="eyes === 1">
      <img style="position: absolute; z-index:3; left:320px; top:0;" src="../assets/e1.png" alt="eyes1" />
    </div>
    <div v-else-if="eyes === 2">
      <img style="position: absolute; z-index:3; left:320px; top:0;" src="../assets/e2.png" alt="eyes2" />
    </div>
    <div v-else-if="eyes === 3">
      <img style="position: absolute; z-index:3; left:320px; top:0;" src="../assets/e3.png" alt="eyes3" />
    </div>
    <div v-else-if="eyes === 4">
      <img style="position: absolute; z-index:3; left:320px; top:0;" src="../assets/e4.png" alt="eyes4" />
    </div>
  </div>
</template>

<script>
export default {
  name: "Character",
  props: {
    name: {
      type: String,
      default: ""
    },
    ears: {
      type: Number,
      default: 1
    },
    hair: {
      type: Number,
      default: 1
    },
    eyes: {
      type: Number,
      default: 1
    }
  }
}
</script>

<style scoped>
.character {
  position: relative;
}
</style>