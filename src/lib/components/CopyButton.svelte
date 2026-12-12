<script lang="ts">
	export let text: string

	import { CopyIcon, CheckIcon } from '@lucide/svelte'

	let checked: boolean = false

	async function copy() {
		await globalThis.navigator.clipboard.writeText(text)
		checked = true
		setTimeout(() => (checked = false), 3000)
	}
</script>

<button type="button" class="group absolute right-4 sm:right-8 top-8" on:click|preventDefault={copy}>
	{#if checked}
		<CheckIcon />
	{:else}
		<CopyIcon />
	{/if}
	<span class="pointer-events-none absolute -top-8 left-1/2 -translate-x-1/2 px-4 py-1 bg-grayer shadow-xl opacity-0 group-hover:opacity-100 transition-opacity text-sm whitespace-nowrap">
		Copy
	</span>
</button>
