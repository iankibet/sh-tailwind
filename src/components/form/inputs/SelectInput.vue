<script setup>
import { computed, onMounted, ref } from 'vue'
import { shApis } from '@iankibetsh/sh-core'
import { normalizeOptions } from '../../../utils/normalizeOptions.js'
import { useTheme } from '../../../theme/useTheme.js'

// class/attrs belong on the <select>; the root is a wrapper for the caret
defineOptions({ inheritAttrs: false })

const props = defineProps({
    modelValue: [String, Number],
    placeholder: String,
    isInvalid: Boolean,
    disabled: Boolean,
    // inline array of options, or omit and provide url
    options: Array,
    // remote source; fetched with { all: 1 } like shframework's SelectInput
    url: String
})
const emit = defineEmits(['update:modelValue', 'clearValidationErrors'])

const t = useTheme('inputs')
const remoteOptions = ref([])
const loading = ref(false)

const items = computed(() => normalizeOptions(props.options ?? remoteOptions.value))

const model = computed({
    get: () => props.modelValue,
    set: (value) => emit('update:modelValue', value)
})

onMounted(() => {
    if (!props.options && props.url) {
        loading.value = true
        shApis.doGet(props.url, { all: 1 }).then(res => {
            const rows = Array.isArray(res.data) ? res.data : (res.data?.data ?? [])
            remoteOptions.value = rows
        }).finally(() => {
            loading.value = false
        })
    }
})
</script>

<template>
    <div :class="t.selectWrapper">
        <select
            v-bind="$attrs"
            v-model="model"
            :disabled="disabled || loading"
            @focus="emit('clearValidationErrors')"
        >
            <option :value="null" disabled>{{ loading ? 'Loading...' : (placeholder || 'Select...') }}</option>
            <option v-for="option in items" :key="option.id" :value="option.id">{{ option.label }}</option>
        </select>
        <!-- the select theme sets appearance-none, so the caret is drawn here -->
        <svg :class="t.selectIcon" viewBox="0 0 20 20" fill="none" stroke="currentColor" stroke-width="1.75" stroke-linecap="round" stroke-linejoin="round" aria-hidden="true">
            <path d="m6 8 4 4 4-4" />
        </svg>
    </div>
</template>
