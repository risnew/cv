<script>
	import '../app.css';
	import cvData from '$lib/data/cv.json';
	import Header from '$lib/components/Header.svelte';
	import Summary from '$lib/components/Summary.svelte';
	import Skills from '$lib/components/Skills.svelte';
	import Experience from '$lib/components/Experience.svelte';
	import Education from '$lib/components/Education.svelte';
	import ThemeToggle from '$lib/components/ThemeToggle.svelte';
	import DownloadButton from '$lib/components/DownloadButton.svelte';
</script>

<svelte:head>
	<title>{cvData.name} – {cvData.title} CV</title>
</svelte:head>

<main class="cv-container">
	<ThemeToggle />

	<Header
		name={cvData.name}
		title={cvData.title}
		contact={cvData.contact}
		showImage={true}
	/>

	<Summary summary={cvData.summary} />

	<Skills skills={cvData.skills} />

	<Experience experience={cvData.experience} />

	<Education education={cvData.education} />

	<DownloadButton {cvData} />

	<footer>
		Built with Svelte
		{#if cvData.contact.github}
			<a
				href="https://github.com/{cvData.contact.github}/cv-svelte"
				target="_blank"
				rel="noopener"
				aria-label="View source on GitHub"
			>
				<svg xmlns="http://www.w3.org/2000/svg" width="18" height="18" viewBox="0 0 24 24" fill="none" stroke="currentColor" stroke-width="2" stroke-linecap="round" stroke-linejoin="round">
					<path d="M15 22v-4a4.8 4.8 0 0 0-1-3.5c3 0 6-2 6-5.5.08-1.25-.27-2.48-1-3.5.28-1.15.28-2.35 0-3.5 0 0-1 0-3 1.5-2.64-.5-5.36-.5-8 0C6 2 5 2 5 2c-.3 1.15-.3 2.35 0 3.5A5.403 5.403 0 0 0 4 9c0 3.5 3 5.5 6 5.5-.39.49-.68 1.05-.85 1.65-.17.6-.22 1.23-.15 1.85v4"/>
					<path d="M9 18c-4.51 2-5-2-7-2"/>
				</svg>
			</a>
		{/if}
	</footer>
</main>

<style>
	:global(body) {
		margin: 0;
	}

	main {
		position: relative;
	}

	footer {
		text-align: center;
		margin-top: 2.5rem;
		padding-top: 1.5rem;
		border-top: 1px solid var(--border-color);
		font-size: 0.9rem;
		color: var(--text-light);
		display: flex;
		align-items: center;
		justify-content: center;
		gap: 0.5rem;
	}

	footer a {
		color: var(--text-light);
		display: inline-flex;
		transition: color 0.2s ease;
	}

	footer a:hover {
		color: var(--primary-color);
	}

	@media print {
		footer {
			display: none;
		}
	}
</style>
