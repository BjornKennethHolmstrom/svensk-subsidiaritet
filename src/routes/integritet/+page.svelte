<script>
  import { locale } from '$lib/stores/i18n';
  import ContentSV from './content.sv.md';
  import ContentEN from './content.en.md';
  import { fade } from 'svelte/transition';
</script>

<svelte:head>
  <title>{$locale === 'sv' ? 'Integritetspolicy' : 'Privacy policy'} · Svensk Subsidiaritet</title>
</svelte:head>

<div class="prose-container" in:fade={{ duration: 200 }}>
  {#if $locale === 'sv'}
    <ContentSV />
  {:else}
    <ContentEN />
  {/if}
</div>
