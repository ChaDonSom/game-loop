<script setup lang="ts">
/**
 * Touch overlay: steering wheel at one bottom corner, brake and gas pedals at the other, gear pill above the pedals.
 * `touchLayout` picks the wheel side. The pedals keep car order in both layouts: brake on the left, gas on the right.
 * Pointer events feed `@/input/touch`. Per-frame visuals are written to the DOM in rAF, not through Vue state.
 */
import { computed, onBeforeUnmount, onMounted, ref, watch } from "vue"
import keys from "@/input/keys"
import { perfOptions } from "@/debug/perfHud"
import {
  EDGE_MARGIN,
  PEDAL_H_FRAC,
  PEDAL_W_FRAC,
  PHONE_WHEEL_RADIUS_FRAC,
  WHEEL_RADIUS_FRAC,
  gear,
  getPedal,
  getWheelAngle,
  getWheelTarget,
  grabWheel,
  longPressGear,
  moveWheel,
  pedalValue,
  releaseWheel,
  setPedal,
  tapGear,
  touchLayout,
  touchVisible,
  type PedalName,
} from "@/input/touch"

/** SLOT. Opacity of the wheel and pedals. */
const CONTROL_OPACITY = 0.75
const GEAR_IDLE_OPACITY = 0.45
const LONG_PRESS_MS = 600
const HIT_FRAC = 1.15
// YOUR CHOICE: the gap arc shows when the gap (wheel degrees) is larger than this. A normal corner vs a slide.
const ARC_SHOW_GAP_DEG = 20
// YOUR CHOICE: above this gap (wheel degrees) the arc gets the `big` class (see `.gap-arc.big` in the CSS).
// YOUR CHOICE: the arc look itself is `.gap-arc` and `.gap-arc.big` in the <style> block below.
const ARC_BIG_GAP_DEG = 180
/** The arc never draws more than this (wheel degrees). A larger gap gets an arrowhead: "keep going". */
const ARC_MAX_DEG = 330

// ----------------------------------------------------
// #region MARK: Layout (recomputed on resize only)
// ----------------------------------------------------

const shortSide = ref(Math.min(window.innerWidth, window.innerHeight))
const coarsePointer = window.matchMedia("(pointer: coarse)")
function onResize() {
  shortSide.value = Math.min(window.innerWidth, window.innerHeight)
}

const px = (n: number) => `${n}px`
const inset = (side: "left" | "right" | "bottom", n: number) => `calc(env(safe-area-inset-${side}) + ${n}px)`

const layout = computed(() => {
  // Wheel side and pedal side. Each control is placed from its own edge, so mirroring only swaps these two names.
  const wheelSide = touchLayout.value.value === "wheel-left" ? "left" : "right"
  const pedalSide = wheelSide === "left" ? "right" : "left"
  const S = shortSide.value
  const isPhone = coarsePointer.matches && S < 500
  const R = S * (isPhone ? PHONE_WHEEL_RADIUS_FRAC : WHEEL_RADIUS_FRAC)
  const hitR = R * HIT_FRAC
  const wheelInset = EDGE_MARGIN + R
  const pedalW = S * PEDAL_W_FRAC
  const pedalH = S * PEDAL_H_FRAC
  const gap = EDGE_MARGIN
  // Pedal offsets from the pedal-side edge. Car order (brake left, gas right) puts gas at the outer slot only when
  // the pedals are on the right.
  const outerPedal = inset(pedalSide, EDGE_MARGIN)
  const innerPedal = inset(pedalSide, EDGE_MARGIN + pedalW + gap)
  const gasOuter = pedalSide === "right"
  return {
    wheel: {
      width: px(hitR * 2),
      height: px(hitR * 2),
      [wheelSide]: inset(wheelSide, wheelInset - hitR),
      bottom: inset("bottom", wheelInset - hitR),
      opacity: CONTROL_OPACITY,
    },
    wheelSvg: { width: px(R * 2), height: px(R * 2) },
    gas: {
      width: px(pedalW),
      height: px(pedalH),
      [pedalSide]: gasOuter ? outerPedal : innerPedal,
      bottom: inset("bottom", EDGE_MARGIN),
      opacity: CONTROL_OPACITY,
    },
    brake: {
      width: px(pedalW),
      height: px(pedalH),
      [pedalSide]: gasOuter ? innerPedal : outerPedal,
      bottom: inset("bottom", EDGE_MARGIN),
      opacity: CONTROL_OPACITY,
    },
    gear: {
      width: px(pedalW * 2 + gap),
      [pedalSide]: inset(pedalSide, EDGE_MARGIN),
      bottom: inset("bottom", EDGE_MARGIN + pedalH + 8),
    },
    // Bottom half, from the wheel edge to the pedal and gear column (with a margin), so a touch that just misses a
    // pedal never reaches the wheel.
    steerZone: { [wheelSide]: "0", [pedalSide]: inset(pedalSide, EDGE_MARGIN * 2 + pedalW * 2 + gap) },
  }
})

// ----------------------------------------------------
// #region MARK: Wheel pointer
// ----------------------------------------------------

const wheelEl = ref<HTMLElement | null>(null)
const wheelSvg = ref<SVGSVGElement | null>(null)
let wheelRotate = ""
let wheelPointer: number | null = null
let wheelCenter = { x: 0, y: 0, radius: 1 }

/** Element that holds the wheel pointer's capture: the wheel itself, or the bottom-half steer zone. */
let wheelCaptureEl: HTMLElement | null = null

/**
 * Any pointer-down on the wheel, or in the bottom half of the screen beside the pedals (the steer zone), grabs the
 * wheel, measured from the wheel center. A new touch on the wheel takes over from the current one, so a fast second
 * grab is never dropped (the old touch may not have sent its pointerup yet). A zone touch never takes over.
 */
function onWheelDown(e: PointerEvent) {
  if (!wheelEl.value) return
  if (wheelPointer !== null) {
    // Only a touch on the wheel itself takes over. A zone touch must not steal steering from the thumb on it.
    if (e.currentTarget !== wheelEl.value) return
    endWheelPointer()
  }
  const rect = wheelEl.value.getBoundingClientRect()
  const hitR = rect.width / 2
  const center = { x: rect.left + hitR, y: rect.top + hitR, radius: hitR / HIT_FRAC }
  const dx = e.clientX - center.x
  const dy = e.clientY - center.y
  wheelCaptureEl = e.currentTarget as HTMLElement
  wheelCaptureEl.setPointerCapture(e.pointerId)
  wheelPointer = e.pointerId
  wheelCenter = center
  grabWheel(dx, dy, center.radius)
}

function onWheelMove(e: PointerEvent) {
  if (e.pointerId !== wheelPointer) return
  moveWheel(e.clientX - wheelCenter.x, e.clientY - wheelCenter.y, wheelCenter.radius)
}

/** Pointer up, cancel, or a lost capture: all end the drag. */
function onWheelUp(e: PointerEvent) {
  if (e.pointerId === wheelPointer) endWheelPointer()
}

function endWheelPointer() {
  if (wheelPointer !== null && wheelCaptureEl?.hasPointerCapture(wheelPointer)) {
    wheelCaptureEl.releasePointerCapture(wheelPointer)
  }
  wheelPointer = null
  wheelCaptureEl = null
  releaseWheel()
}

// ----------------------------------------------------
// #region MARK: Pedal pointers
// ----------------------------------------------------

const pedalEls = { throttle: ref<HTMLElement | null>(null), brake: ref<HTMLElement | null>(null) }
const pedalFills = { throttle: ref<HTMLElement | null>(null), brake: ref<HTMLElement | null>(null) }
const pedalPointers: Record<PedalName, { id: number; bottom: number; height: number } | null> = {
  throttle: null,
  brake: null,
}

function onPedalDown(name: PedalName, e: PointerEvent) {
  const el = pedalEls[name].value
  if (pedalPointers[name] || !el) return
  const rect = el.getBoundingClientRect()
  el.setPointerCapture(e.pointerId)
  pedalPointers[name] = { id: e.pointerId, bottom: rect.bottom, height: rect.height }
  setPedal(name, pedalValue(e.clientY, rect.bottom, rect.height))
}

function onPedalMove(name: PedalName, e: PointerEvent) {
  const held = pedalPointers[name]
  if (held?.id !== e.pointerId) return
  setPedal(name, pedalValue(e.clientY, held.bottom, held.height))
}

function onPedalUp(name: PedalName, e: PointerEvent) {
  if (pedalPointers[name]?.id !== e.pointerId) return
  pedalEls[name].value?.releasePointerCapture(e.pointerId)
  pedalPointers[name] = null
  setPedal(name, 0)
}

// ----------------------------------------------------
// #region MARK: Gear pill
// ----------------------------------------------------

let gearTimer: ReturnType<typeof setTimeout> | null = null
let gearLongFired = false
const gearPressed = ref(false)

function onGearDown(e: PointerEvent) {
  ;(e.currentTarget as HTMLElement).setPointerCapture(e.pointerId)
  gearPressed.value = true
  gearLongFired = false
  gearTimer = setTimeout(() => {
    gearLongFired = true
    longPressGear()
  }, LONG_PRESS_MS)
}

function endGear(tap: boolean) {
  if (gearTimer) clearTimeout(gearTimer)
  gearTimer = null
  gearPressed.value = false
  if (tap && !gearLongFired) tapGear()
}

// ----------------------------------------------------
// #region MARK: Show / hide
// ----------------------------------------------------

const drivingKeys = new Set(Object.keys(keys))

function releaseAll() {
  endWheelPointer()
  for (const name of ["throttle", "brake"] as const) {
    pedalPointers[name] = null
    setPedal(name, 0)
  }
  endGear(false)
}

function onAnyPointerDown(e: PointerEvent) {
  if (e.pointerType === "touch") touchVisible.value = true
}
function onKeyDown(e: KeyboardEvent) {
  if (drivingKeys.has(e.code)) touchVisible.value = false
}
function onGamepadConnected() {
  touchVisible.value = false
}

watch(touchVisible, (visible) => {
  if (!visible) releaseAll()
})

// ----------------------------------------------------
// #region MARK: Per-frame visuals
// ----------------------------------------------------

const gapArc = ref<SVGCircleElement | null>(null)
const gapArcTurn = ref<HTMLElement | null>(null)
const gapHeadTurn = ref<HTMLElement | null>(null)
const gapHead = ref<SVGPathElement | null>(null)

const RAD_TO_DEG = 180 / Math.PI
/** Last values written to the arc, so unchanged frames touch no DOM. */
const arcState = { shown: false, rotate: "", dash: "", big: false, head: "" }

/**
 * Gap arc: from the current notch to the target, along the rim. Hidden when the gap is small.
 * Drawn as a circle with a dash (`pathLength` 360, so dash units are degrees) turned into place, plus a turned
 * arrowhead. Only transforms and the dash change per frame: no SVG geometry, so no layout each frame.
 */
function drawGapArc(angle: number, target: number) {
  const arc = gapArc.value
  const head = gapHead.value
  const arcTurn = gapArcTurn.value
  const headTurn = gapHeadTurn.value
  if (!arc || !head || !arcTurn || !headTurn) return
  const gapDeg = (target - angle) * RAD_TO_DEG
  const shown = !perfOptions.noArc && Math.abs(gapDeg) > ARC_SHOW_GAP_DEG
  if (shown !== arcState.shown) {
    arcState.shown = shown
    arc.style.display = shown ? "" : "none"
  }
  if (!shown) {
    if (arcState.head) {
      arcState.head = ""
      head.style.display = "none"
    }
    return
  }
  const angleDeg = angle * RAD_TO_DEG
  const spanDeg = Math.sign(gapDeg) * Math.min(Math.abs(gapDeg), ARC_MAX_DEG)
  // A circle's stroke starts at 3 o'clock and runs clockwise. Wheel angles start at 12 o'clock: −90°.
  const rotate = `rotate(${(Math.min(angleDeg, angleDeg + spanDeg) - 90).toFixed(0)}deg)`
  // Whole degrees: the layer repaints only when the dash changes, not on every tiny change of the target.
  const dash = `${Math.abs(spanDeg).toFixed(0)} 360`
  if (rotate !== arcState.rotate) arcTurn.style.transform = arcState.rotate = rotate
  if (dash !== arcState.dash) arc.setAttribute("stroke-dasharray", (arcState.dash = dash))
  const big = Math.abs(gapDeg) > ARC_BIG_GAP_DEG
  if (big !== arcState.big) arc.classList.toggle("big", (arcState.big = big))
  // Arrowhead at the far end when the gap is longer than the arc can show. Drawn at 12 o'clock pointing clockwise.
  const headTransform =
    Math.abs(gapDeg) > ARC_MAX_DEG ? `rotate(${(angleDeg + spanDeg).toFixed(1)}deg) scaleX(${Math.sign(spanDeg)})` : ""
  if (headTransform !== arcState.head) {
    arcState.head = headTransform
    head.style.display = headTransform ? "" : "none"
    if (headTransform) headTurn.style.transform = headTransform
  }
}

let frame = 0
function draw() {
  frame = requestAnimationFrame(draw)
  if (!touchVisible.value) return
  const angle = getWheelAngle()
  const target = getWheelTarget()
  // CSS transform on the whole <svg> box: the compositor turns it. Turning SVG content forces a layout each frame.
  const rotate = `rotate(${(angle * RAD_TO_DEG).toFixed(2)}deg)`
  if (wheelSvg.value && rotate !== wheelRotate) wheelSvg.value.style.transform = wheelRotate = rotate
  drawGapArc(angle, target)
  for (const name of ["throttle", "brake"] as const) {
    const fill = pedalFills[name].value
    if (fill) fill.style.height = `${getPedal(name) * 100}%`
  }
}

onMounted(() => {
  window.addEventListener("pointerdown", onAnyPointerDown, { capture: true })
  window.addEventListener("keydown", onKeyDown)
  window.addEventListener("gamepadconnected", onGamepadConnected)
  window.addEventListener("resize", onResize)
  window.addEventListener("orientationchange", onResize)
  frame = requestAnimationFrame(draw)
})

onBeforeUnmount(() => {
  window.removeEventListener("pointerdown", onAnyPointerDown, { capture: true })
  window.removeEventListener("keydown", onKeyDown)
  window.removeEventListener("gamepadconnected", onGamepadConnected)
  window.removeEventListener("resize", onResize)
  window.removeEventListener("orientationchange", onResize)
  cancelAnimationFrame(frame)
  if (gearTimer) clearTimeout(gearTimer)
})

const throttleEl = pedalEls.throttle
const brakeEl = pedalEls.brake
const throttleFill = pedalFills.throttle
const brakeFill = pedalFills.brake
</script>

<template>
  <div v-show="touchVisible" class="touch-root" @contextmenu.prevent>
    <!-- Bottom half: a missed grab still grabs the wheel. Under the other controls, so they keep their own touches. -->
    <div
      class="steer-zone"
      :style="layout.steerZone"
      @pointerdown="onWheelDown"
      @pointermove="onWheelMove"
      @pointerup="onWheelUp"
      @pointercancel="onWheelUp"
      @lostpointercapture="onWheelUp"
    />
    <div
      ref="wheelEl"
      class="control wheel"
      :style="layout.wheel"
      @pointerdown="onWheelDown"
      @pointermove="onWheelMove"
      @pointerup="onWheelUp"
      @pointercancel="onWheelUp"
      @lostpointercapture="onWheelUp"
    >
      <svg ref="wheelSvg" class="wheel-face" viewBox="-1 -1 2 2" :style="layout.wheelSvg" aria-hidden="true">
        <g>
          <circle r="0.86" fill="none" stroke="#1d1d22" stroke-width="0.2" />
          <circle r="0.86" fill="none" stroke="#e8e8ec" stroke-width="0.08" />
          <g stroke="#e8e8ec" stroke-width="0.12" stroke-linecap="round">
            <line x1="0.2" y1="0" x2="0.8" y2="0" />
            <line x1="-0.2" y1="0" x2="-0.8" y2="0" />
            <line x1="0" y1="0.2" x2="0" y2="0.8" />
          </g>
          <circle r="0.22" fill="#1d1d22" stroke="#e8e8ec" stroke-width="0.06" />
          <rect x="-0.06" y="-0.98" width="0.12" height="0.24" rx="0.03" fill="#ff8a1f" />
        </g>
      </svg>
      <!--
        Gap arc and arrowhead: each in its own HTML layer, turned with a CSS transform on the layer. That runs on the
        compositor. Turning SVG content instead (attribute or CSS) forces a layout every frame.
      -->
      <div ref="gapArcTurn" class="gap-layer">
        <svg viewBox="-1 -1 2 2" :style="layout.wheelSvg" aria-hidden="true">
          <circle ref="gapArc" class="gap-arc" r="1.05" pathLength="360" style="display: none" />
        </svg>
      </div>
      <div ref="gapHeadTurn" class="gap-layer">
        <svg viewBox="-1 -1 2 2" :style="layout.wheelSvg" aria-hidden="true">
          <path ref="gapHead" class="gap-head" d="M 0.14 -1.05 L 0 -1.15 L 0 -0.95 Z" style="display: none" />
        </svg>
      </div>
    </div>

    <div
      ref="brakeEl"
      class="control pedal"
      :style="layout.brake"
      @pointerdown="onPedalDown('brake', $event)"
      @pointermove="onPedalMove('brake', $event)"
      @pointerup="onPedalUp('brake', $event)"
      @pointercancel="onPedalUp('brake', $event)"
    >
      <div ref="brakeFill" class="fill brake-fill" />
      <span class="label">BRAKE</span>
    </div>

    <div
      ref="throttleEl"
      class="control pedal"
      :style="layout.gas"
      @pointerdown="onPedalDown('throttle', $event)"
      @pointermove="onPedalMove('throttle', $event)"
      @pointerup="onPedalUp('throttle', $event)"
      @pointercancel="onPedalUp('throttle', $event)"
    >
      <div ref="throttleFill" class="fill gas-fill" />
      <span class="label">GAS</span>
    </div>

    <div
      class="control gear"
      :style="{ ...layout.gear, opacity: gearPressed ? CONTROL_OPACITY : GEAR_IDLE_OPACITY }"
      @pointerdown="onGearDown"
      @pointerup="endGear(true)"
      @pointercancel="endGear(false)"
    >
      <span class="chip">{{ gear }}</span>
    </div>
  </div>
</template>

<style scoped>
.touch-root {
  position: fixed;
  inset: 0;
  pointer-events: none;
  z-index: 10;
}
.control {
  position: absolute;
  pointer-events: auto;
  touch-action: none;
  user-select: none;
  -webkit-user-select: none;
  -webkit-touch-callout: none;
  -webkit-tap-highlight-color: transparent;
}
.wheel {
  display: flex;
  align-items: center;
  justify-content: center;
  border-radius: 50%;
}
.wheel svg {
  display: block;
  overflow: visible;
}
.steer-zone {
  position: absolute;
  bottom: 0;
  height: 50%;
  pointer-events: auto;
  touch-action: none;
  -webkit-tap-highlight-color: transparent;
}
/* YOUR CHOICE: the gap arc look. Can you read it without looking straight at the wheel? */
.gap-arc {
  fill: none;
  stroke: #ffd166;
  stroke-width: 0.1;
  stroke-linecap: round;
  opacity: 0.8;
}
.gap-arc.big {
  stroke: #ff6b3d;
  opacity: 1;
}
.wheel-face {
  will-change: transform;
}
.gap-layer {
  position: absolute;
  inset: 0;
  display: flex;
  align-items: center;
  justify-content: center;
  pointer-events: none;
  will-change: transform;
}
.gap-layer svg {
  display: block;
  overflow: visible;
}
.gap-head {
  fill: #ff6b3d;
}
.pedal {
  box-sizing: border-box;
  border: 2px solid rgba(232, 232, 236, 0.8);
  border-radius: 10px;
  background: rgba(29, 29, 34, 0.35);
  overflow: hidden;
}
.fill {
  position: absolute;
  left: 0;
  right: 0;
  bottom: 0;
  height: 0;
}
.gas-fill {
  background: rgba(88, 196, 120, 0.85);
}
.brake-fill {
  background: rgba(230, 80, 70, 0.85);
}
.label {
  position: absolute;
  left: 0;
  right: 0;
  bottom: 8px;
  text-align: center;
  font:
    600 11px/1 system-ui,
    sans-serif;
  letter-spacing: 0.08em;
  color: #e8e8ec;
}
.gear {
  min-height: 44px;
  display: flex;
  align-items: center;
  justify-content: center;
}
.chip {
  white-space: nowrap;
  padding: 4px 12px;
  border-radius: 999px;
  background: rgba(29, 29, 34, 0.7);
  border: 1px solid rgba(232, 232, 236, 0.8);
  color: #e8e8ec;
  font:
    600 12px/1 system-ui,
    sans-serif;
  letter-spacing: 0.08em;
}
</style>
