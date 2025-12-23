<template>
  <v-container>
    <div class="text-center mb-4">
      <h1>Frontend Developer Assignment</h1>
    </div>

    <template id="sectionA">
      <h1 class="mb-4">PART A: Code Reading & Debugging</h1>
      <h2 class="mb-4">Code Reading</h2>
      <div>a. What will be logged to the console, and why?</div>
      <div>
        result : 1,0 เพราะ this.count ถูกตั้งค่าเริ่มต้นไว้ที่ 0 เมื่อเริ่มรัน
        Page เสร็จ mounted จะทำงาน ซึ่งมีการเรียก this.count++
        หมายความว่าจะเริ่มบวกทีละหนึ่ง ใน watch เมื่อ this.count
        มีการเปลี่ยนแปลงค่าเริ่มทำงาน ทำให้ console.log(newVal, oldVal)
        ออกมาเป็นค่า 1,0
      </div>
      <div class="mt-2">b. When will doubled be re-computed?</div>
      <div>
        result : doubled จะทำงานตอนที่ this.count มีการเปลี่ยนแปลงค่า
        ยกตัวอย่างเช่น ตอนเริ่มรัน Page ถ้าเรา console.log(doubled)
        ออกมาค่ามันจะเท่ากับ 2 เพราะเราได้ทำการ return ค่า this.count * 2 ออกมา
      </div>

      <h2 class="my-4">Debugging</h2>
      <div>a. Does this code contain a bug?</div>
      <div>
        result : มีโอกาสเกิด error ได้ เนื่องจาก title ที่ถูกส่งจาก page มายัง
        component ไม่ได้กำหนดค่าเริ่มต้นไว้ที่ component
        และยังมีการเรียกใช้โดยการปรับให้เป็นตัวใหญ่ หากในกรณีหน้า page เรียกใช้
        แล้วไม่ได้ส่งค่า title มา จะทำให้เกิด undefined ทำให้ค่า title ที่
        component error ได้
      </div>
      <div class="mt-2">
        b. If there is any bug, how would you fix it to make it safe?
      </div>
      <div>
        result : กำหนดค่าเริ่มต้นให้กับ title title: { type: String, default:
        ''} ถ้ากำหนดแบบนี้ เมื่อ page ไม่ได้ส่งค่า title มา จะทำให้ค่า title
        ที่อยู่ component จะเป็นค่าว่าง หรือไม่ก็ดักที่ upperTitle โดยใส่ if
        (!this.title) return ''; และปรับ return เป็น
        String(this.title).toUpperCase(); ก็จะแก้ไขได้เหมือนกัน
      </div>
    </template>

    <br />
    <v-divider></v-divider>
    <br />

    <template id="sectionB">
      <h1>PART B: Coding & Algorithms</h1>
      <v-row justify="center">
        <v-col cols="12">
          <h2 class="mb-4">1. Implement a groupBy function.</h2>

          <v-row class="mb-4" align="center">
            <v-col cols="12" sm="6">
              <v-select
                v-model="selectedType"
                :items="availableTypes"
                placeholder="เลือกประเภทสินค้า (Filter by Type)"
                outlined
                dense
                hide-details
              ></v-select>
            </v-col>

            <v-col cols="12" sm="6">
              <v-btn
                color="error"
                outlined
                :disabled="!selectedType"
                @click="clearFilter"
              >
                Clear Filter
              </v-btn>
            </v-col>
          </v-row>

          <div v-if="filteredMenu.length > 0">
            <v-row>
              <v-col
                v-for="(item, i) in filteredMenu"
                :key="i"
                cols="12"
                sm="6"
                md="4"
              >
                <v-card outlined>
                  <v-card-title class="text-h6 pb-1">
                    {{ item.title }}
                  </v-card-title>

                  <v-card-text>
                    <div>
                      <span style="text-transform: capitalize"
                        >Type : {{ item.type }}</span
                      >
                    </div>
                    <div>
                      Status :
                      <span
                        v-if="item.isOnline"
                        class="success--text text-caption"
                        >Online</span
                      >
                      <span v-else class="grey--text text-caption"
                        >Offline</span
                      >
                    </div>
                    <div>
                      Price: <strong>${{ item.price }}</strong>
                    </div>
                    <div>Stock: {{ item.stock }}</div>
                  </v-card-text>
                </v-card>
              </v-col>
            </v-row>
          </div>

          <div v-else class="text-center grey--text mt-5">
            ไม่พบข้อมูลสินค้า
          </div>
        </v-col>
      </v-row>

      <v-row justify="center">
        <v-col cols="12">
          <h2 class="mb-4">
            2. Implement a function to remove duplicate values from an array
            without using Set.
          </h2>

          <v-row>
            <v-col
              v-for="(user, index) in deduplicatedList"
              :key="index"
              cols="12"
              md="6"
              lg="4"
            >
              <v-card outlined class="pa-3 fill-height">
                <v-list-item class="px-1" three-line>
                  <v-list-item-content class="pt-0">
                    <div class="text-overline mb-1">
                      Created: {{ formattedDate(user.createdAt) }}
                    </div>
                    <v-list-item-title class="text-h6 mb-1">
                      {{ user.firstName }} {{ user.lastName }}
                      <span
                        :class="user.isActive ? 'green--text' : 'grey--text'"
                        style="font-size: 14px"
                        >({{ user.age }} year.)</span
                      >
                    </v-list-item-title>
                    <v-list-item-subtitle>
                      <v-icon small left>mdi-email</v-icon>: &nbsp;{{
                        user.email
                      }}
                    </v-list-item-subtitle>
                    <v-list-item-subtitle>
                      <v-icon small left>mdi-phone</v-icon>: &nbsp;{{
                        user.phone
                      }}
                    </v-list-item-subtitle>
                  </v-list-item-content>
                </v-list-item>

                <v-divider class="my-2"></v-divider>

                <div>
                  <span class="text-caption mr-2">Tags:</span>
                  <template v-if="user.tags && user.tags.length > 0">
                    <v-chip
                      v-for="(tag, tIndex) in user.tags"
                      :key="tIndex"
                      x-small
                      class="mr-1"
                      color="primary"
                      outlined
                    >
                      {{ tag }}
                    </v-chip>
                  </template>
                  <span v-else class="text-caption grey--text"
                    >- No Tags -</span
                  >
                </div>
              </v-card>
            </v-col>
          </v-row>
        </v-col>
      </v-row>

      <v-row justify="center">
        <v-col cols="12">
          <h2 class="mb-4">
            3. Create a /users page and a userList.vue component with these
            following
          </h2>
          <div class="text-center">
            <v-btn
              @click="toUser()"
              depressed
              color="primary"
              style="text-transform: capitalize"
            >
              <v-icon left> mdi-account-group </v-icon>
              Go to Page User
            </v-btn>
          </div>
        </v-col>
      </v-row>
    </template>

    <br />
    <v-divider></v-divider>
    <br />

    <template id="sectionC">
      <h1 class="mb-4">PART C: SCSS & Styling</h1>
      <ShowCase />
    </template>
  </v-container>
</template>

<script>
import moment from 'moment'
import menuDataQ1 from '~/data/PartB_Q1_In.json'
import menuDataQ2 from '~/data/PartB_Q2_In.json'
import ShowCase from '~/components/showCase.vue'

export default {
  name: 'IndexPage',
  components: {
    ShowCase,
  },
  data() {
    return {
      menu: menuDataQ1,
      selectedType: null,
      list: menuDataQ2,
    }
  },

  computed: {
    availableTypes() {
      const types = this.menu.map((item) => item.type)
      const uniqueTypes = [...new Set(types)]
      return uniqueTypes.map((type) => ({
        text: type.charAt(0).toUpperCase() + type.slice(1),
        value: type,
      }))
    },

    filteredMenu() {
      if (!this.selectedType) {
        return this.menu
      }
      return this.menu.filter((item) => item.type === this.selectedType)
    },

    deduplicatedList() {
      const uniqueUsers = []

      this.list.forEach((incomingUser) => {
        const incomingEmail = incomingUser.email.toLowerCase().trim()
        const incomingPhone = this.normalizePhone(incomingUser.phone)
        const existingIndex = uniqueUsers.findIndex((existingUser) => {
          // Email ตรงกัน
          const existingEmail = existingUser.email.toLowerCase().trim()
          const isEmailMatch = existingEmail === incomingEmail

          // ชื่อ + นามสกุล + เบอร์โทร ตรงกัน
          const existingPhone = this.normalizePhone(existingUser.phone)
          const isNamePhoneMatch =
            existingUser.firstName === incomingUser.firstName &&
            existingUser.lastName === incomingUser.lastName &&
            existingPhone === incomingPhone

          return isEmailMatch || isNamePhoneMatch
        })

        if (existingIndex > -1) {
          const existingUser = uniqueUsers[existingIndex]
          const mergedTags = [...existingUser.tags]
          incomingUser.tags.forEach((tag) => {
            if (!mergedTags.includes(tag)) {
              mergedTags.push(tag)
            }
          })

          uniqueUsers[existingIndex] = {
            ...existingUser,
            tags: mergedTags,
          }
        } else {
          uniqueUsers.push({
            ...incomingUser,
            tags: [...incomingUser.tags],
          })
        }
      })
      console.log('uniqueUsers = ', uniqueUsers)

      return uniqueUsers
    },
  },

  methods: {
    clearFilter() {
      this.selectedType = null
    },

    normalizePhone(phone) {
      if (!phone) return ''
      let digits = phone.replace(/\D/g, '')

      if (digits.startsWith('66')) {
        digits = '0' + digits.substring(2)
      }
      return digits
    },

    formattedDate(time) {
      if (!time) return ''
      return moment(time).format('DD/MM/YY')
    },

    toUser() {
      this.$router.push('/user')
    },
  },
}
</script>
