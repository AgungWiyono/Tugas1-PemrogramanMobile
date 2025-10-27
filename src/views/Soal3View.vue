<template>
  <div class="container">
    <div class="row">
      <div class="col-md-6 container-fluid">
        <h2>Jawaban Soal 3</h2>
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

function checkPrime(digit: number, primeDigits: number[]): boolean {
  for (let item of primeDigits) {
    if (digit % item == 0) {
      return false;
    }
  }
  return true;
}

function primeRender(maxDigit: number): string {
  let primeDigits: number[] = [2];
  for (let loop = 3; loop <= maxDigit; loop++) {
    let isPrime: boolean = checkPrime(loop, primeDigits);
    if (isPrime) {
      primeDigits.push(loop);
    }
  }
  return primeDigits.join(" ");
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
      let lastDigitStr: string = inputNIM.slice(-2);
      let lastDigit: number = parseInt(lastDigitStr) + 10;

      this.result = primeRender(lastDigit);
    },
  },
});
</script>
