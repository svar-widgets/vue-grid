<script setup>
defineOptions({ name: "GridInlineEditorsCombo" });

import { ref, computed, onMounted } from "vue";
import { SuggestDropdown } from "@svar-ui/vue-core";

const props = defineProps({
  editor: {},
  onaction: { type: Function },
  onsave: { type: Function },
  onapply: { type: Function },
  oncancel: { type: Function },
});

const value = computed(() => props.editor.value);
const text = ref(props.editor.renderedValue);
const filterOptions = ref(props.editor.options);

const template = computed(() => props.editor?.config?.template);
const cell = computed(() => props.editor?.config?.cell);
const dropdown = computed(() => props.editor?.config?.dropdown ?? {});

const dropdownOptions = computed(() => ({
  trackScroll: true,
  ...dropdown.value,
}));

const index = computed(() =>
  filterOptions.value.findIndex((a) => a.id === value.value),
);

function updateValue({ id }) {
  props.onapply(id);
  props.onsave();
}

let navigate;
const keydown = ref(null);

function ready(ev) {
  navigate = ev.navigate;
  keydown.value = ev.keydown;
  navigate(index.value);
}

function input() {
  filterOptions.value = text.value
    ? props.editor.options.filter((i) =>
        i.label.toLowerCase().includes(text.value.toLowerCase()),
      )
    : props.editor.options;

  if (filterOptions.value.length) navigate(-Infinity);
  else navigate(null);
}

function cancelDropdown(ev) {
  const target = ev?.target;
  if (target instanceof Element && target.closest(".wx-cell.wx-editor")) return;
  props.oncancel(true);
}

const node = ref(null);
onMounted(() => {
  node.value.focus();
});
</script>

<template>
  <input
    class="wx-input"
    ref="node"
    v-model="text"
    @input="input"
    @keydown="(e) => keydown(e, index)"
  />
  <SuggestDropdown
    :items="filterOptions"
    :onready="ready"
    :onselect="updateValue"
    v-bind="dropdownOptions"
    :oncancel="cancelDropdown"
  >
    <template #default="{ option }">
      <template v-if="template">{{ template(option) }}</template>
      <component
        v-else-if="cell"
        :is="cell"
        :data="option"
        :onaction="onaction"
      />
      <template v-else>{{ option.label }}</template>
    </template>
  </SuggestDropdown>
</template>

<style scoped>
.wx-input {
  height: 100%;
  width: 100%;
  border: none;
  outline: none;
  padding-left: 8px;
  font: inherit;
  background: var(--wx-background);
  color: var(--wx-color-font);
  border: 1px solid var(--wx-color-primary);
}
</style>
