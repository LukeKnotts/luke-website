<template>
  <div>
    <Layout>
      <h1>ID Systems for Musical Scales</h1>
      <p>by Luke Knotts</p>
      <hr />
      <h2>Binary Scale IDs</h2>
      <p>
        When making a website, having a numeric ID for each musical scale is
        useful. <i>Ian Ring</i> used binary representations of musical scales on
        their music theory
        <a href="https://ianring.com/musictheory/">website</a>. An example of
        the system is below.
      </p>
      <IdExample
        :getscalefunction="
          (id, edo) => {
            return scaleID().scale_from_bin(scaleID().bin(id, edo), edo);
          }
        "
        :show_binary="true"
        >Binary Scale IDs</IdExample
      >
      <p>
        A binary system is cool because it can be calculated quickly by
        computers. It is also cool because it sorts all scales with lower notes
        before listing scales that use higher notes. It can be slightly awkward
        to work with however, because the order isn't always intuitive. The fact
        that scale No.16 is <PcSet>4</PcSet> while No.32 is <PcSet>5</PcSet>
        only makes sense if you recognize that 16 and 32 are the fourth and
        fifth powers of two.
      </p>
      <h2>Lexicographic Scale IDs</h2>
      <p>Hello.</p>
    </Layout>
  </div>
</template>

<script setup>
import Layout from "~/pages/musthy/components/Layout.vue";
import IdExample from "~/pages/musthy/components/IdExample.vue";
import PcSet from "~/pages/musthy/components/PcSet.vue";

import scaleID from "~/pages/musthy/composables/scaleid";
</script>
