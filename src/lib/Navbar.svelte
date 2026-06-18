<script lang="ts">
	let isOpen = $state(false);

	function scrollTo(id: string) {
		document.getElementById(id)?.scrollIntoView({ behavior: 'smooth' });
		isOpen = false;
	}

	const links = ['Features', 'Pricing', 'How it Works'];
	const linkIds = ['features', 'pricing', 'how-to-get-started'];
</script>

<nav class="fixed w-full z-50 bg-[#6C74FF] border-b-2 border-black">
	<div class="container mx-auto px-8 sm:px-12 lg:px-16">
		<div class="flex justify-between items-center h-16">
			<!-- Logo -->
			<a href="/" class="flex items-center gap-3 hover:opacity-80 transition-opacity">
				<img src="/icon.svg" alt="Bumprs Logo" width="44" height="44" class="rounded-full" />
				<span class="font-bold text-xl text-white tracking-tight">Bumprs</span>
			</a>

			<!-- Desktop Menu -->
			<div class="hidden md:flex items-center gap-10">
				{#each links as label, i}
					<button
						onclick={() => scrollTo(linkIds[i])}
						class="text-white hover:text-white/80 transition-colors font-semibold text-base tracking-wide relative group cursor-pointer"
					>
						{label}
						<span class="absolute -bottom-1 left-0 w-0 h-0.5 bg-white transition-all group-hover:w-full"></span>
					</button>
				{/each}
				<button
					onclick={() => scrollTo('pricing')}
					class="bg-white text-[#6C74FF] px-6 py-2 font-bold text-base tracking-wide
					border-2 border-black shadow-[4px_4px_0px_0px_rgba(0,0,0,1)]
					hover:translate-x-[4px] hover:translate-y-[4px] hover:shadow-none
					active:translate-x-[4px] active:translate-y-[4px] active:shadow-none
					transition-all duration-200 cursor-pointer"
				>
					Get Started
				</button>
			</div>

			<!-- Mobile Menu Button -->
			<button
				class="md:hidden text-white p-2 hover:bg-black/10 transition-colors cursor-pointer"
				onclick={() => (isOpen = !isOpen)}
				aria-label="Toggle menu"
			>
				<div class="w-6 h-5 flex flex-col justify-between">
					<span class="w-full h-0.5 bg-white transform transition-all {isOpen ? 'rotate-45 translate-y-2' : ''}"></span>
					<span class="w-full h-0.5 bg-white transition-all {isOpen ? 'opacity-0' : ''}"></span>
					<span class="w-full h-0.5 bg-white transform transition-all {isOpen ? '-rotate-45 -translate-y-2' : ''}"></span>
				</div>
			</button>
		</div>

		<!-- Mobile Menu -->
		{#if isOpen}
			<div class="md:hidden border-t-2 border-black py-6 bg-[#6C74FF]">
				<div class="flex flex-col gap-6 px-4">
					{#each links as label, i}
						<button
							onclick={() => scrollTo(linkIds[i])}
							class="text-white hover:text-white/80 transition-colors font-semibold text-xl tracking-wide text-left cursor-pointer"
						>
							{label}
						</button>
					{/each}
					<button
						onclick={() => scrollTo('pricing')}
						class="bg-white text-[#6C74FF] px-8 py-3 font-bold text-lg tracking-wide
						border-2 border-black shadow-[4px_4px_0px_0px_rgba(0,0,0,1)]
						hover:translate-x-[4px] hover:translate-y-[4px] hover:shadow-none
						active:translate-x-[4px] active:translate-y-[4px] active:shadow-none
						transition-all duration-200 cursor-pointer"
					>
						Get Started
					</button>
				</div>
			</div>
		{/if}
	</div>
</nav>
