<script setup>
const props = defineProps(["edo", "include_transpositions"]);

const model = defineModel();

import scaleID from "~/pages/musthy/composables/scaleid.js";
const sid = scaleID();
</script>

<template>
  <div>
    <p>
      The current tuning is <span class="highlight">{{ props.edo }}edo</span>.
      There
      {{
        (
          include_transpositions
            ? sid.count_scales_in_edo(props.edo, true) == 1
            : sid.count_scales_in_edo(props.edo) == 1
        )
          ? "is"
          : "are"
      }}
      {{
        include_transpositions
          ? sid.count_scales_in_edo(props.edo, true).toLocaleString()
          : sid.count_scales_in_edo(props.edo).toLocaleString()
      }}
      {{
        (
          include_transpositions
            ? sid.count_scales_in_edo(props.edo, true) == 1
            : sid.count_scales_in_edo(props.edo) == 1
        )
          ? "scale"
          : "scales"
      }}
      {{
        include_transpositions
          ? "(including transpositions"
          : "(no transpositions"
      }}, including the empty set), in this tuning.
    </p>
  </div>
</template>
