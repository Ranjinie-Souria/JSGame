<template>
  <div class="creator">

    <Character
      :ears="ears"
      :hair="hair"
      :eyes="eyes"
    />

    <label id="ears">
      <select v-model.number="ears">
        <option :value="1">Cat</option>
        <option :value="2">Dog</option>
        <option :value="3">Rabbit</option>
        <option :value="4">Fish</option>
      </select>
    </label>

    <label id="hair">
      <select v-model.number="hair">
        <option :value="1">Pink</option>
        <option :value="2">Blonde</option>
        <option :value="3">Blue</option>
        <option :value="4">Green</option>
      </select>
    </label>

    <label id="eyes">
      <select v-model.number="eyes">
        <option :value="1">Red</option>
        <option :value="2">Green</option>
        <option :value="3">Orange</option>
        <option :value="4">Blue</option>
      </select>
    </label>

  </div>
</template>

<script>
import Character from './Character.vue'

const char = { name: "Mako", ears: 1, hair: 1, eyes: 1 }

export default {
  name: 'CharacterCreator',

  components: {
    Character
  },

  data() {
    return {
      ears: 1,
      hair: 1,
      eyes: 1
    }
  },

  mounted() {
    this.ears = char.ears
    this.hair = char.hair
    this.eyes = char.eyes
  }
}
</script>

<style scoped>
</style>