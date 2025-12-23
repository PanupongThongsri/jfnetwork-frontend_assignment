<template>
  <div>
    <div class="my-4">
      <v-btn
        @click="toBack()"
        depressed
        color="gray"
        style="text-transform: capitalize"
      >
        <v-icon left> mdi-arrow-left-circle </v-icon>
        Go Back
      </v-btn>
    </div>
    <h1 class="mb-4">User</h1>
    <UserList :data="data" />
  </div>
</template>

<script>
import UserList from '~/components/userList.vue'
import menuDataQ3 from '@/data/PartB_Q3_In.json'

export default {
  name: 'UserPage',
  components: {
    UserList,
  },
  data() {
    return {
      data: [...menuDataQ3].sort((a, b) => a.age - b.age),
    }
  },

  methods: {
    toBack() {
      this.$router.push('/')
    },
  },
}
</script>
