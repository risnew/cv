<script>
	import { onMount } from 'svelte';

	let isDark = false;

	onMount(() => {
		// Check for saved preference
		const saved = localStorage.getItem('theme');
		if (saved) {
			isDark = saved === 'dark';
		} else {
			// Check system preference
			isDark = window.matchMedia('(prefers-color-scheme: dark)').matches;
		}
		applyTheme();
	});

	function toggleTheme() {
		isDark = !isDark;
		applyTheme();
		localStorage.setItem('theme', isDark ? 'dark' : 'light');
	}

	function applyTheme() {
		if (typeof document !== 'undefined') {
			document.documentElement.setAttribute('data-theme', isDark ? 'dark' : 'light');
		}
	}
</script>

<button
	class="theme-toggle"
	on:click={toggleTheme}
	aria-label="Toggle {isDark ? 'light' : 'dark'} mode"
	aria-pressed={isDark}
>
	{#if isDark}
		<svg xmlns="http://www.w3.org/2000/svg" width="16" height="16" viewBox="0 0 24 24" fill="none" stroke="currentColor" stroke-width="2" stroke-linecap="round" stroke-linejoin="round">
			<circle cx="12" cy="12" r="4"/>
			<path d="M12 2v2"/>
			<path d="M12 20v2"/>
			<path d="m4.93 4.93 1.41 1.41"/>
			<path d="m17.66 17.66 1.41 1.41"/>
			<path d="M2 12h2"/>
			<path d="M20 12h2"/>
			<path d="m6.34 17.66-1.41 1.41"/>
			<path d="m19.07 4.93-1.41 1.41"/>
		</svg>
		Light Mode
	{:else}
		<svg xmlns="http://www.w3.org/2000/svg" width="16" height="16" viewBox="0 0 24 24" fill="none" stroke="currentColor" stroke-width="2" stroke-linecap="round" stroke-linejoin="round">
			<path d="M12 3a6 6 0 0 0 9 9 9 9 0 1 1-9-9Z"/>
		</svg>
		Dark Mode
	{/if}
</button>

<style>
	.theme-toggle {
		position: absolute;
		top: 1.5rem;
		right: 1.5rem;
		background: var(--primary-color);
		color: white;
		border: none;
		border-radius: 6px;
		padding: 0.5rem 1rem;
		cursor: pointer;
		font-size: 0.9rem;
		font-weight: 500;
		transition: background 0.2s ease, transform 0.2s ease;
		display: flex;
		align-items: center;
		gap: 0.5rem;
	}

	.theme-toggle:hover {
		background: var(--primary-hover);
		transform: translateY(-1px);
	}

	.theme-toggle:active {
		transform: translateY(0);
	}

	@media (max-width: 600px) {
		.theme-toggle {
			position: static;
			width: 100%;
			justify-content: center;
			margin-bottom: 1rem;
		}
	}

	@media print {
		.theme-toggle {
			display: none;
		}
	}
</style>
