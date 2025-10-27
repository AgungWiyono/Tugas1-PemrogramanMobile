<template>
  <div class="container">
    <div class="row">
      <div class="col-md-6 container-fluid">
        <h2>Jawaban Soal 2</h2>
        <div class="mt-5">
          <label for="inputNIM" class="form-label text-start"
            >Masukkan NIM</label
          >
          <input
            v-model="nim"
            type="number"
            class="form-control"
            id="inputNIM"
          />
        </div>
        <div class="d-grid mt-2">
          <button @click="renderNIM" class="btn btn-primary" type="button">
            Eksekusi
          </button>
        </div>
        <div class="mt-4 text-start">
          <p>Hasil Render</p>
          <pre>{{ result }}</pre>
        </div>
      </div>
    </div>
  </div>
</template>

<script lang="ts">
import { defineComponent } from "vue";

function renderDeret(startDigit: number, step: number): string {
  let elements: number[] = [];
  let currentNumber: number = startDigit;

  for (let loop = 0; loop < 10; loop++) {
    elements.push(currentNumber);
    currentNumber += step;
  }
  return elements.join(" ");
}

export default defineComponent({
  data() {
    return {
      nim: 0,
      result: "-",
    };
  },
  methods: {
    renderNIM() {
      let inputNIM: string = this.nim.toString();
      let startDigitStr: string = inputNIM.slice(-2);
      let stepDigitStr: string = inputNIM.slice(-3, -2);

      let startDigit: number = parseInt(startDigitStr);
      let stepDigit: number = parseInt(stepDigitStr);
      this.result = renderDeret(startDigit, stepDigit);
    },
  },
});
</script>
