<script setup>
import { nextTick, onBeforeUnmount, onMounted, ref } from 'vue'
import { gsap } from 'gsap'

const boxes = ref([
  { id: 'box-1' },
  { id: 'box-2' },
  { id: 'box-3' },
])

const boxRefs = ref([])

const slotClasses = ['-top-20 z-30', 'top-0 z-20', 'top-20 z-10']
let isLoopRunning = false
let activeTimeline = null
let entryTween = null
let loopDelay = null

const setBoxRef = (element, index) => {
  boxRefs.value[index] = element
}

const rotateBoxes = () => {
  const lastBox = boxes.value.at(-1)

  if (!lastBox) {
    return
  }

  boxes.value = [lastBox, ...boxes.value.slice(0, -1)]
}

const playRotation = () => {
  const currentBoxes = boxRefs.value.filter(Boolean)

  if (!isLoopRunning || currentBoxes.length < 3) {
    return
  }

  const step = currentBoxes[1].offsetTop - currentBoxes[0].offsetTop

  activeTimeline = gsap
    .timeline({
      defaults: {
        duration: 0.8,
        ease: 'power2.inOut',
      },
      onComplete: async () => {
        if (!isLoopRunning) {
          return
        }

        rotateBoxes()

        await nextTick()

        if (!isLoopRunning) {
          return
        }

        const updatedBoxes = boxRefs.value.filter(Boolean)

        gsap.set(updatedBoxes, { clearProps: 'transform,opacity' })
        gsap.set(updatedBoxes[0], { y: -step, opacity: 0 })

        entryTween = gsap.to(updatedBoxes[0], {
          y: 0,
          opacity: 1,
          duration: 0.45,
          ease: 'power2.out',
          onComplete: () => {
            gsap.set(updatedBoxes[0], { clearProps: 'transform,opacity' })

            if (isLoopRunning) {
              loopDelay = gsap.delayedCall(0.4, playRotation)
            }
          },
        })
      },
    })
    .to(currentBoxes[0], { y: step }, 0)
    .to(currentBoxes[1], { y: step }, 0)
    .to(currentBoxes[2], { y: step, opacity: 0 }, 0)
}

onMounted(async () => {
  isLoopRunning = true
  await nextTick()
  playRotation()
})

onBeforeUnmount(() => {
  isLoopRunning = false

  activeTimeline?.kill()
  entryTween?.kill()
  loopDelay?.kill()

  const currentBoxes = boxRefs.value.filter(Boolean)

  gsap.killTweensOf(currentBoxes)
  gsap.set(currentBoxes, { clearProps: 'transform,opacity' })
})
</script>

<template>
  <div class="w-full h-full flex flex-col items-center justify-center">
    <div class="relative h-80 w-80">
      <div
        v-for="(box, index) in boxes"
        :key="box.id"
        :ref="(element) => setBoxRef(element, index)"
        class="box absolute left-1/2 -translate-x-1/2 rounded-xl rotate-x-50 rotate-z-45 border-b-8 border-r-8 shadow-2xl shadow-gray-400/50"
        :class="slotClasses[index]"
      ></div>
    </div>
  </div>
</template>

<style scoped>
.box {
  width: 200px;
  height: 200px;
  background-color: #35495e;
}
</style>
