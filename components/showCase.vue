<template>
  <div class="product-page">
    <div class="container">
      <div class="gallery-section">
        <div class="main-image">
          <img :src="currentImage" alt="Mercedes Benz" />
        </div>

        <div class="carousel">
          <button class="nav-btn left" @click="prevImage">&lt;</button>

          <div ref="thumbContainer" class="thumbnails">
            <div
              class="thumb-item"
              v-for="(img, index) in images"
              :key="index"
              :class="{ active: index === currentIndex }"
              @click="selectImage(index)"
            >
              <img :src="img" alt="thumb" />
            </div>
          </div>

          <button class="nav-btn right" @click="nextImage">&gt;</button>
        </div>
      </div>

      <div class="info-section">
        <h1 class="brand-name">Mercedes-Benz</h1>
        <h2 class="model-name">E200 AMG Line</h2>

        <table class="spec-table">
          <tbody>
            <tr v-for="(value, label) in specs" :key="label">
              <td class="label">{{ label }}:</td>
              <td class="value">{{ value }}</td>
            </tr>
          </tbody>
        </table>
      </div>
    </div>
  </div>
</template>

<script>
export default {
  name: 'ShowCaseComponentPage',
  data() {
    return {
      currentIndex: 2,
      images: [
        'https://pngimg.com/d/mercedes_PNG80135.png',
        'https://images.unsplash.com/photo-1617788138017-80ad40651399?auto=format&fit=crop&w=1000&q=80',
        'https://pngimg.com/d/mercedes_PNG80135.png',
        'https://images.unsplash.com/photo-1563720223185-11003d516935?auto=format&fit=crop&w=1000&q=80',
        'https://pngimg.com/d/mercedes_PNG80135.png',
        'https://images.unsplash.com/photo-1618843479313-40f8afb4b4d8?auto=format&fit=crop&w=1000&q=80',
      ],

      specs: {
        Type: 'GY',
        Version: '35 TFSI',
        'Master Number': '137749178',
        'Type Approval Number': '1AC270',
        'Production From / To': '2020 -',
        'Engine Power (Kw/Ps)': '110/150',
        'System Power (Kw/Ps)': '180/210',
        PCD: '5/112',
        'Center Bore': '57,1 Mm',
        Fuel: 'Hybrid Gasoline/E',
        'Axis Load Front': '1145 Kg',
        'Axis Load Rear': '1250 Kg',
        'Max Speed': '232',
      },
    }
  },
  computed: {
    currentImage() {
      return this.images[this.currentIndex]
    },
  },
  methods: {
    selectImage(index) {
      this.currentIndex = index
      this.scrollToActive()
    },

    nextImage() {
      if (this.currentIndex < this.images.length - 1) {
        this.currentIndex++
      } else {
        this.currentIndex = 0
      }
    },

    prevImage() {
      if (this.currentIndex > 0) {
        this.currentIndex--
      } else {
        this.currentIndex = this.images.length - 1
      }
    },
  },
}
</script>

<style lang="scss" scoped>
$c-text-primary: #000000;
$c-text-secondary: #666666;
$c-bg-black: #000000;
$c-bg-white: #ffffff;
$c-bg-row-odd: #f9f9f9;
$c-bg-hover: #e0e0e0;
$c-border-active: #666666;
$c-bg-active: #cccccc;
$c-arrow: #8cdba3;

$bp-mobile: 600px;
$bp-tablet: 960px;

@mixin font-main {
  font-family: 'Arial', sans-serif;
}

@mixin text-h1 {
  @include font-main;
  font-size: 24px;
  font-weight: 700;
  color: $c-text-primary;

  @media (max-width: $bp-mobile) {
    font-size: 20px;
  }
}

@mixin text-h2 {
  @include font-main;
  font-size: 16px;
  font-weight: 400;
  color: $c-text-secondary;
  margin-bottom: 20px;

  @media (max-width: $bp-mobile) {
    font-size: 14px;
    margin-bottom: 15px;
  }
}

@mixin text-table-label {
  @include font-main;
  font-size: 14px;
  font-weight: 600;
  color: $c-text-secondary;

  @media (max-width: $bp-mobile) {
    font-size: 12px;
  }
}

@mixin text-table-value {
  @include font-main;
  font-size: 14px;
  font-weight: 400;
  color: $c-text-secondary;
  text-transform: uppercase;

  @media (max-width: $bp-mobile) {
    font-size: 12px;
  }
}

.product-page {
  display: flex;
  justify-content: center;
  padding: 40px;
  background-color: $c-bg-white;

  @media (max-width: $bp-mobile) {
    padding: 15px;
  }
}

.container {
  display: flex;
  flex-direction: row;
  max-width: 1200px;
  width: 100%;
  gap: 50px;

  @media (max-width: $bp-tablet) {
    flex-direction: column;
    gap: 30px;
  }
}

.gallery-section {
  flex: 1.5;
  display: flex;
  flex-direction: column;
  align-items: center;
  width: 100%;

  .main-image {
    width: 100%;
    margin-bottom: 20px;
    height: 300px;
    display: flex;
    align-items: center;
    justify-content: center;

    @media (max-width: $bp-mobile) {
      height: 200px;
    }

    img {
      max-width: 100%;
      max-height: 100%;
      object-fit: contain;
    }
  }

  .carousel {
    display: flex;
    align-items: center;
    width: 100%;
    justify-content: space-between;

    .nav-btn {
      background: none;
      border: none;
      font-size: 20px;
      color: $c-arrow;
      cursor: pointer;
      padding: 0 10px;
      transition: transform 0.2s;

      @media (max-width: $bp-mobile) {
        padding: 0 5px;
        font-size: 24px;
      }

      &:hover {
        transform: scale(1.2);
      }
    }

    .thumbnails {
      display: flex;
      gap: 10px;
      overflow-x: auto;
      scroll-behavior: smooth;
      padding-bottom: 5px;

      &::-webkit-scrollbar {
        display: none;
      }
      -ms-overflow-style: none;
      scrollbar-width: none;

      .thumb-item {
        flex: 0 0 auto;
        width: 80px;
        height: 50px;
        padding: 5px;
        cursor: pointer;
        border-bottom: 3px solid transparent;
        opacity: 0.6;
        transition: all 0.3s ease;

        @media (max-width: $bp-mobile) {
          width: 60px;
          height: 40px;
        }

        img {
          width: 100%;
          height: 100%;
          object-fit: cover;
        }

        &.active {
          opacity: 1;
          border-bottom: 3px solid $c-border-active;
          background-color: $c-bg-active;
        }

        &:hover {
          opacity: 1;
        }
      }
    }
  }
}

.info-section {
  flex: 1;
  width: 100%;

  .brand-name {
    @include text-h1;
    margin: 0;
  }

  .model-name {
    @include text-h2;
  }

  .spec-table {
    width: 100%;
    border-collapse: collapse;

    tr {
      &:nth-child(odd) {
        background-color: $c-bg-row-odd;
      }

      &:hover {
        background-color: $c-bg-hover;
        cursor: pointer;
      }

      td {
        padding: 10px 15px;
        border: none;

        @media (max-width: $bp-mobile) {
          padding: 8px 10px;
        }

        &.label {
          @include text-table-label;
          width: 40%;
        }

        &.value {
          @include text-table-value;
        }
      }
    }
  }
}
</style>
