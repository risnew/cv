<script>
	import { base } from '$app/paths';

	export let name;
	export let title;
	export let contact;
	export let showImage = true;
</script>

<header class="header-section">
	{#if showImage}
		<img src="{base}/preview.webp" alt="{name} - {title}" class="profile-img" />
	{/if}
	<div class="header-content">
		<h1>{name}</h1>
		<p class="title">{title}</p>
		<div class="contact-info">
			{#if contact.email}
				<a href="mailto:{contact.email}">
					<svg xmlns="http://www.w3.org/2000/svg" width="16" height="16" viewBox="0 0 24 24" fill="none" stroke="currentColor" stroke-width="2" stroke-linecap="round" stroke-linejoin="round">
						<rect width="20" height="16" x="2" y="4" rx="2"/><path d="m22 7-8.97 5.7a1.94 1.94 0 0 1-2.06 0L2 7"/>
					</svg>
					{contact.email}
				</a>
			{/if}
			{#if contact.phone}
				<a href="tel:+46{contact.phone.replace(/^0/, '')}">
					<svg xmlns="http://www.w3.org/2000/svg" width="16" height="16" viewBox="0 0 24 24" fill="none" stroke="currentColor" stroke-width="2" stroke-linecap="round" stroke-linejoin="round">
						<path d="M22 16.92v3a2 2 0 0 1-2.18 2 19.79 19.79 0 0 1-8.63-3.07 19.5 19.5 0 0 1-6-6 19.79 19.79 0 0 1-3.07-8.67A2 2 0 0 1 4.11 2h3a2 2 0 0 1 2 1.72 12.84 12.84 0 0 0 .7 2.81 2 2 0 0 1-.45 2.11L8.09 9.91a16 16 0 0 0 6 6l1.27-1.27a2 2 0 0 1 2.11-.45 12.84 12.84 0 0 0 2.81.7A2 2 0 0 1 22 16.92z"/>
					</svg>
					{contact.phone}
				</a>
			{/if}
			{#if contact.github}
				<a href="https://github.com/{contact.github}" target="_blank" rel="noopener">
					<svg xmlns="http://www.w3.org/2000/svg" width="16" height="16" viewBox="0 0 24 24" fill="none" stroke="currentColor" stroke-width="2" stroke-linecap="round" stroke-linejoin="round">
						<path d="M15 22v-4a4.8 4.8 0 0 0-1-3.5c3 0 6-2 6-5.5.08-1.25-.27-2.48-1-3.5.28-1.15.28-2.35 0-3.5 0 0-1 0-3 1.5-2.64-.5-5.36-.5-8 0C6 2 5 2 5 2c-.3 1.15-.3 2.35 0 3.5A5.403 5.403 0 0 0 4 9c0 3.5 3 5.5 6 5.5-.39.49-.68 1.05-.85 1.65-.17.6-.22 1.23-.15 1.85v4"/>
						<path d="M9 18c-4.51 2-5-2-7-2"/>
					</svg>
					{contact.github}
				</a>
			{/if}
			{#if contact.linkedin}
				<a href="https://linkedin.com/in/{contact.linkedin}" target="_blank" rel="noopener">
					<svg xmlns="http://www.w3.org/2000/svg" width="16" height="16" viewBox="0 0 24 24" fill="none" stroke="currentColor" stroke-width="2" stroke-linecap="round" stroke-linejoin="round">
						<path d="M16 8a6 6 0 0 1 6 6v7h-4v-7a2 2 0 0 0-2-2 2 2 0 0 0-2 2v7h-4v-7a6 6 0 0 1 6-6z"/>
						<rect width="4" height="12" x="2" y="9"/><circle cx="4" cy="4" r="2"/>
					</svg>
					LinkedIn
				</a>
			{/if}
		</div>
	</div>
</header>

<style>
	.header-section {
		display: flex;
		align-items: center;
		gap: 1.5rem;
		margin-bottom: 1.5rem;
		padding-right: 120px;
	}

	.header-content {
		flex: 1;
	}

	h1 {
		font-size: 2.5rem;
		margin: 0 0 0.25rem 0;
		font-weight: 600;
		letter-spacing: 0.5px;
	}

	.title {
		color: var(--text-muted);
		font-size: 1.1rem;
		margin: 0;
	}

	.profile-img {
		width: 100px;
		height: 100px;
		border-radius: 50%;
		object-fit: cover;
		border: 4px solid var(--primary-color);
		box-shadow: 0 4px 12px var(--accent-shadow);
	}

	.contact-info {
		display: flex;
		flex-wrap: wrap;
		gap: 1rem;
		font-size: 0.95rem;
		margin-top: 0.75rem;
	}

	.contact-info a {
		display: inline-flex;
		align-items: center;
		gap: 0.4rem;
		color: var(--primary-color);
		text-decoration: none;
		transition: opacity 0.2s ease;
	}

	.contact-info a:hover {
		text-decoration: underline;
	}

	.contact-info svg {
		flex-shrink: 0;
	}

	@media (max-width: 600px) {
		.header-section {
			flex-direction: column;
			align-items: center;
			text-align: center;
			padding-right: 0;
		}

		h1 {
			font-size: 1.8rem;
		}

		.contact-info {
			flex-direction: column;
			gap: 0.5rem;
			align-items: center;
		}

		.profile-img {
			width: 80px;
			height: 80px;
		}
	}
</style>
