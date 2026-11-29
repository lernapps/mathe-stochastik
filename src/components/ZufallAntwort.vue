<script setup lang="ts">
// Die Felder einer Zufall-Übung. Sie meldet jede Änderung mit eingabe: die Werte, sobald jedes Feld etwas hat, sonst
// undefined. „Prüfen“ und „Lösung zeigen“ samt Rechenweg kommen vom explainer; Enter in einem Feld prüft auch. Kein
// Block.
import { reactive, useId, watch } from "vue";
import { type Feld, HINWEIS, leereWerte, vollstaendig } from "./ZufallAntwort.ts";

const props = defineProps<{
  felder: Feld[];
  weg?: string[];
  geloest?: boolean;
  /** Ob der explainer die Antwort geprüft hat (checked der Übung). */
  versucht?: boolean;
}>();
const emit = defineEmits<{ eingabe: [werte: Record<string, string> | undefined] }>();

const id = useId();
const werte = reactive<Record<string, string>>(leereWerte(props.felder));

watch(werte, () => emit("eingabe", vollstaendig(werte, props.felder) ? { ...werte } : undefined));
</script>

<template>
  <div class="zufall-antwort">
    <p v-for="f in felder" :key="f.id" class="question-number">
      <label :for="`${id}-${f.id}`">{{ f.label }}</label>
      {{ " " }}
      <input
        :id="`${id}-${f.id}`"
        v-model="werte[f.id]"
        type="text"
        inputmode="text"
        autocomplete="off"
        spellcheck="false"
      />
    </p>
    <p v-if="felder.length > 0" class="question-hint">{{ HINWEIS }}</p>
  </div>
</template>

<style scoped>
.zufall-antwort label {
  font-weight: 600;
}
</style>
