<script setup lang="ts">
import { useThemeStore } from '@/store/modules/theme';
import { $t } from '@/locales';
import SettingItem from '../../../components/setting-item.vue';

defineOptions({
  name: 'ThemeColor'
});

const themeStore = useThemeStore();

function handleUpdateColor(color: string, key: App.Theme.ThemeColorKey) {
  themeStore.updateThemeColors(key, color);
}

const brandColorSwatches: string[] = [
  '#3b82f6',
  '#6366f1',
  '#8b5cf6',
  '#0ea5e9',
  '#22c55e',
  '#f43f5e',
  '#f97316',
  '#646cff'
];

const swatches: string[] = [
  '#3b82f6',
  '#6366f1',
  '#8b5cf6',
  '#a855f7',
  '#0ea5e9',
  '#06b6d4',
  '#f43f5e',
  '#ef4444',
  '#ec4899',
  '#d946ef',
  '#f97316',
  '#f59e0b',
  '#eab308',
  '#84cc16',
  '#22c55e',
  '#10b981'
];
</script>

<template>
  <NDivider>{{ $t('theme.appearance.brandColor.title') }}</NDivider>
  <div class="flex-col-stretch gap-12px">
    <SettingItem key="brand-color" :label="$t('theme.appearance.brandColor.label')">
      <div class="flex flex-col gap-12px">
        <div class="flex items-center gap-12px">
          <div class="w-90px">
            <NColorPicker
              :value="themeStore.themeColors.primary"
              :show-alpha="false"
              :swatches="brandColorSwatches"
              @update:value="handleUpdateColor($event, 'primary')"
            />
          </div>
          <span class="text-gray-500 text-xs">{{ $t('theme.appearance.brandColor.desc') }}</span>
        </div>
        <div class="flex flex-wrap gap-8px">
          <div
            v-for="color in brandColorSwatches"
            :key="color"
            class="w-28px h-28px rounded cursor-pointer border-2 transition-transform hover:scale-110"
            :class="{
              'border-primary': themeStore.themeColors.primary === color,
              'border-transparent': themeStore.themeColors.primary !== color
            }"
            :style="{ backgroundColor: color }"
            @click="handleUpdateColor(color, 'primary')"
          />
        </div>
      </div>
    </SettingItem>
  </div>

  <NDivider>{{ $t('theme.appearance.themeColor.title') }}</NDivider>
  <div class="flex-col-stretch gap-12px">
    <SettingItem key="recommend-color" :label="$t('theme.appearance.recommendColor')">
      <template #suffix>
        <IconTooltip>
          <p>
            <span class="pr-12px">{{ $t('theme.appearance.recommendColorDesc') }}</span>
            <br />
            <NButton
              text
              tag="a"
              href="https://uicolors.app/create"
              target="_blank"
              rel="noopener noreferrer"
              class="text-gray"
            >
              https://uicolors.app/create
            </NButton>
          </p>
        </IconTooltip>
      </template>
      <NSwitch v-model:value="themeStore.recommendColor" />
    </SettingItem>

    <SettingItem
      v-for="(_, key) in themeStore.themeColors"
      :key="key"
      :label="$t(`theme.appearance.themeColor.${key}`)"
    >
      <template v-if="key === 'info'" #suffix>
        <NCheckbox v-model:checked="themeStore.isInfoFollowPrimary">
          {{ $t('theme.appearance.themeColor.followPrimary') }}
        </NCheckbox>
      </template>
      <div class="w-90px">
        <NColorPicker
          :value="themeStore.themeColors[key]"
          :disabled="key === 'info' && themeStore.isInfoFollowPrimary"
          :show-alpha="false"
          :swatches="swatches"
          @update:value="handleUpdateColor($event, key)"
        />
      </div>
    </SettingItem>
  </div>
</template>

<style scoped></style>
