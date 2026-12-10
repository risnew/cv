<script>
	import '../app.css';
	import cvData from '$lib/data/cv.json';
	import Header from '$lib/components/Header.svelte';
	import Summary from '$lib/components/Summary.svelte';
	import Experience from '$lib/components/Experience.svelte';
	import Education from '$lib/components/Education.svelte';
	import ThemeToggle from '$lib/components/ThemeToggle.svelte';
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

	<Experience experience={cvData.experience} />

	<Education education={cvData.education} />
</main>

<style>
	:global(body) {
		margin: 0;
	}

	main {
		position: relative;
	}
</style>
