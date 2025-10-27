<template>
  <div class="container">
    <div class="row">
      <div class="col-md-6 container-fluid">
        <h2>Jawaban Soal 1</h2>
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

function renderTriangle(maxVal: number): string {
  let full_text = "";
  for (let loop = 1; loop <= maxVal; loop++) {
    let elements: number[] = [];
    for (let inner_loop = 1; inner_loop <= loop; inner_loop++) {
      elements.push(inner_loop);
    }
    let text: string = elements.join(" ") + "\n";
    full_text += text;
  }
  return full_text;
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
      let nim_str: string = this.nim.toString();
      let last_digit: string = nim_str[nim_str.length - 1];

      this.result = renderTriangle(parseInt(last_digit));
    },
  },
});
</script>
