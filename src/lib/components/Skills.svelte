<script>
	export let skills;
</script>

<section class="section">
	<h2>
		<svg xmlns="http://www.w3.org/2000/svg" width="20" height="20" viewBox="0 0 24 24" fill="none" stroke="currentColor" stroke-width="2" stroke-linecap="round" stroke-linejoin="round">
			<path d="M14.7 6.3a1 1 0 0 0 0 1.4l1.6 1.6a1 1 0 0 0 1.4 0l3.77-3.77a6 6 0 0 1-7.94 7.94l-6.91 6.91a2.12 2.12 0 0 1-3-3l6.91-6.91a6 6 0 0 1 7.94-7.94l-3.76 3.76z"/>
		</svg>
		Skills
	</h2>
	<div class="skills-container" role="list">
		{#each skills as skill, i}
			<span
				class="skill-tag"
				class:animate-in={true}
				style="animation-delay: {0.05 * i}s"
				data-tooltip={skill.description}
				role="listitem"
				tabindex="0"
				aria-label="{skill.name}: {skill.description}"
			>
				{skill.name}
			</span>
		{/each}
	</div>
</section>

<style>
	.section {
		margin-bottom: 1.5rem;
	}

	h2 {
		color: var(--primary-color);
		border-bottom: 2px solid var(--border-color);
		padding-bottom: 0.5rem;
		margin: 2rem 0 1rem 0;
		font-size: 1.4rem;
		font-weight: 600;
		display: flex;
		align-items: center;
		gap: 0.5rem;
	}

	.skills-container {
		display: flex;
		flex-wrap: wrap;
		gap: 0.5rem;
		margin-top: 0.5rem;
	}

	.skill-tag {
		position: relative;
		background: var(--skill-bg);
		color: var(--skill-text);
		padding: 0.4rem 0.9rem;
		border-radius: 20px;
		font-size: 0.9rem;
		font-weight: 500;
		cursor: default;
		transition: transform 0.2s ease, box-shadow 0.2s ease;
		animation: fadeInUp 0.4s ease forwards;
		opacity: 0;
	}

	.skill-tag:hover {
		transform: translateY(-2px);
		box-shadow: 0 4px 12px var(--accent-shadow);
	}

	.skill-tag:focus {
		outline: 2px solid var(--primary-color);
		outline-offset: 2px;
	}

	/* Tooltip */
	.skill-tag[data-tooltip]::after {
		content: attr(data-tooltip);
		position: absolute;
		background: var(--tooltip-bg, #333);
		color: var(--tooltip-text, #fff);
		padding: 0.75rem 1rem;
		border-radius: 8px;
		bottom: calc(100% + 10px);
		left: 50%;
		transform: translateX(-50%);
		white-space: normal;
		min-width: 200px;
		max-width: 300px;
		font-size: 0.85rem;
		font-weight: 400;
		line-height: 1.5;
		text-align: left;
		opacity: 0;
		pointer-events: none;
		transition: opacity 0.3s ease;
		z-index: 100;
		box-shadow: 0 4px 16px rgba(0, 0, 0, 0.2);
	}

	.skill-tag[data-tooltip]:hover::after,
	.skill-tag[data-tooltip]:focus::after {
		opacity: 1;
	}

	@keyframes fadeInUp {
		from {
			opacity: 0;
			transform: translateY(10px);
		}
		to {
			opacity: 1;
			transform: translateY(0);
		}
	}

	@media (max-width: 600px) {
		.skills-container {
			justify-content: center;
		}

		.skill-tag {
			font-size: 0.85rem;
			padding: 0.3rem 0.7rem;
		}

		.skill-tag[data-tooltip]::after {
			min-width: 150px;
			max-width: 200px;
			font-size: 0.8rem;
		}
	}

	@media print {
		.skill-tag::after {
			display: none;
		}
	}
</style>
