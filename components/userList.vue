<template>
  <div>
    <div class="mb-3" style="justify-self: end">
      <v-btn color="primary" outlined small @click="sortByAgeDesc">
        <v-icon left>mdi-sort-numeric-descending</v-icon>
        เรียงอายุ มาก -> น้อย
      </v-btn>

      <v-btn color="grey" outlined small class="ml-2" @click="resetSort">
        Reset
      </v-btn>
    </div>

    <div>
      <v-data-table
        :headers="headers"
        :items="data"
        class="elevation-0"
        :sort-by.sync="sortBy"
        :sort-desc.sync="sortDesc"
      >
      </v-data-table>
    </div>
  </div>
</template>

<script>
export default {
  name: 'UserComponentPage',
  props: {
    data: {
      type: Array,
      default: () => [],
    },
  },

  data() {
    return {
      sortBy: 'id',
      sortDesc: false,
      headers: [
        { text: 'no', value: 'id', align: 'center', sortable: false },
        { text: 'name', value: 'name', sortable: false },
        { text: 'email', value: 'email', sortable: false },
        { text: 'age', value: 'age', sortable: false },
        { text: 'role', value: 'role', sortable: false },
      ],
    }
  },

  methods: {
    sortByAgeDesc() {
      this.sortBy = 'age'
      this.sortDesc = true
    },

    resetSort() {
      this.sortBy = 'id'
      this.sortDesc = false
    },
  },
}
</script>
