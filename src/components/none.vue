<template>
  <div>
    <q-item>
      <q-item-section>
        <div class="column items-center q-my-md">
          <q-img no-spinner :src="imageSrc('/images/noRecord.png')" style="width: 100px;" />
          <div class="text-body1 text-grey text-center">暂无数据</div>
        </div>
      </q-item-section>
    </q-item>
  </div>
</template>

<script setup lang="ts">
defineOptions({
  name: 'NoneComponents'
})

import { imageSrc } from 'src/utils'
</script>
