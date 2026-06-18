<script lang="ts">
	import Navbar from '$lib/Navbar.svelte';

	const DISCORD_URL = 'https://discord.gg/DncXMXDJRP';

	const steps = [
		{
			step: '1',
			title: 'Join Our Server',
			description: 'Join our server and open a ticket to get started',
			clickable: true
		},
		{
			step: '2',
			title: 'Give Us Your Server Invite Link',
			description: 'We will add the bot to your server and set it up to bump your server automatically'
		},
		{
			step: '3',
			title: 'Watch It Grow',
			description: 'Sit back and watch your server grow'
		}
	];

	const features = [
		{
			title: 'Auto Bumping',
			description:
				'Set it up once and let our bot handle the rest. Your server will be automatically bumped at optimal times to maximize visibility and growth.',
			icon: 'M13 7h8m0 0v8m0-8l-8 8-4-4-6 6'
		},
		{
			title: '24/7 Support',
			description:
				'Our dedicated support team is always here to help. Whether you need assistance with setup or have questions about your server growth, we have you covered.',
			icon: 'M18.364 5.636l-3.536 3.536m0 5.656l3.536 3.536M9.172 9.172L5.636 5.636m3.536 9.192l-3.536 3.536M21 12a9 9 0 11-18 0 9 9 0 0118 0zm-5 0a4 4 0 11-8 0 4 4 0 018 0z'
		}
	];

	function scrollTo(id: string) {
		document.getElementById(id)?.scrollIntoView({ behavior: 'smooth' });
	}
</script>

<Navbar />

<main class="bg-[#6C74FF] text-white">

	<!-- Hero -->
	<section class="min-h-screen flex items-center relative">
		<div class="container mx-auto px-4">
			<div class="max-w-6xl mx-auto">
				<div class="flex flex-col items-start ml-0 lg:ml-32">
					<div class="space-y-8 mb-12 text-left max-w-2xl">
						<h1 class="text-4xl sm:text-5xl lg:text-6xl font-bold leading-[1.1] tracking-tight">
							<span class="block mb-2">Don't Waste Time</span>
							<span class="text-black relative inline-block">
								Bumping Your Server
								<span class="absolute -bottom-2 left-0 w-full h-1 bg-black"></span>
							</span>
						</h1>
						<p class="text-base sm:text-lg text-white/90">
							Set it up once, and watch your server grow.
						</p>
					</div>

					<button
						onclick={() => scrollTo('features')}
						class="group relative bg-black text-white border-2 border-black
						shadow-[8px_8px_0px_0px_rgba(255,255,255,0.3)]
						hover:translate-x-[8px] hover:translate-y-[8px] hover:shadow-none
						transition-all duration-200 cursor-pointer select-none"
					>
						<div class="flex items-center gap-4 px-8 py-4">
							<span class="text-xl font-bold">How it works?</span>
							<svg
								class="w-6 h-6 transform transition-transform group-hover:translate-y-1"
								fill="none"
								viewBox="0 0 24 24"
								stroke="currentColor"
							>
								<path
									stroke-linecap="round"
									stroke-linejoin="round"
									stroke-width="3"
									d="M19 14l-7 7m0 0l-7-7m7 7V3"
								/>
							</svg>
						</div>
					</button>
				</div>
			</div>
		</div>
	</section>

	<!-- Features -->
	<section id="features" class="min-h-screen flex items-center bg-white relative border-t-2 border-black scroll-mt-16">
		<div class="container mx-auto px-4 sm:px-6 py-20 sm:py-32">
			<div class="max-w-6xl mx-auto">
				<div class="text-center mb-16 sm:mb-20">
					<div class="flex items-center justify-center gap-2 mb-6">
						<div class="h-1 w-12 bg-[#6C74FF]"></div>
						<span class="font-bold text-[#6C74FF] uppercase tracking-wider text-sm">Features</span>
						<div class="h-1 w-12 bg-[#6C74FF]"></div>
					</div>
					<h2 class="text-3xl sm:text-4xl lg:text-5xl font-bold text-black mb-6">Simple Yet Powerful</h2>
					<p class="text-lg text-black/70 max-w-2xl mx-auto">
						Focus on growing your community while we handle the rest
					</p>
				</div>

				<div class="grid grid-cols-1 md:grid-cols-2 gap-8 max-w-5xl mx-auto">
					{#each features as feature}
						<div
							class="group relative bg-white p-8 sm:p-10 border-2 border-black
							shadow-[8px_8px_0px_0px_rgba(108,116,255,1)]
							hover:translate-x-[8px] hover:translate-y-[8px] hover:shadow-none
							transition-all duration-200"
						>
							<div
								class="bg-[#6C74FF] text-white p-4 w-fit mb-6
								shadow-[4px_4px_0px_0px_rgba(0,0,0,1)]
								group-hover:shadow-none group-hover:translate-x-[4px] group-hover:translate-y-[4px]
								transition-all duration-200"
							>
								<svg class="w-8 h-8" fill="none" viewBox="0 0 24 24" stroke="currentColor">
									<path stroke-linecap="round" stroke-linejoin="round" stroke-width="2" d={feature.icon} />
								</svg>
							</div>
							<h3 class="text-2xl sm:text-3xl font-bold mb-4 text-black">{feature.title}</h3>
							<p class="text-lg text-black/70 leading-relaxed">{feature.description}</p>
						</div>
					{/each}
				</div>
			</div>
		</div>
	</section>

	<!-- How to Get Started -->
	<section id="how-to-get-started" class="min-h-screen flex items-center bg-white relative border-t-2 border-black scroll-mt-24">
		<div class="container mx-auto px-4 py-20 sm:py-32">
			<div class="max-w-3xl mx-auto">
				<div
					class="bg-[#6C74FF] p-6 sm:p-12 border-2 border-black
					shadow-[4px_4px_0px_0px_rgba(0,0,0,1)]
					hover:translate-x-[4px] hover:translate-y-[4px] hover:shadow-none
					transition-all duration-200"
				>
					<div class="flex items-center gap-3 mb-8 sm:mb-12">
						<div class="h-0.5 w-6 bg-white"></div>
						<span class="font-bold text-white uppercase tracking-wider text-[10px] sm:text-xs">How to Get Started</span>
						<div class="h-0.5 w-6 bg-white"></div>
					</div>

					<div class="space-y-10 sm:space-y-16">
						{#each steps as item, i}
							<div class="text-white group/item relative">
								<div class="absolute -left-3 sm:-left-6 top-0 bottom-0 w-0.5 bg-white/20"></div>
								<div
									class="flex gap-4 sm:gap-8 items-start {item.clickable ? 'cursor-pointer' : ''}"
									onclick={() => item.clickable && window.open(DISCORD_URL, '_blank')}
									role={item.clickable ? 'button' : undefined}
									tabindex={item.clickable ? 0 : undefined}
									onkeydown={(e) => item.clickable && e.key === 'Enter' && window.open(DISCORD_URL, '_blank')}
								>
									<span
										class="bg-black text-white w-10 h-10 sm:w-14 sm:h-14 rounded-full flex items-center justify-center text-lg sm:text-2xl font-black shrink-0
										border-2 border-white/20
										group-hover/item:bg-white group-hover/item:text-[#6C74FF] group-hover/item:border-white
										transition-all duration-200 {item.clickable ? 'group-hover/item:scale-110' : ''}"
									>
										{item.step}
									</span>
									<div>
										<h3 class="text-xl sm:text-2xl font-bold mb-2 sm:mb-3">{item.title}</h3>
										<p class="text-base sm:text-lg text-white/80">{item.description}</p>
									</div>
								</div>
							</div>
						{/each}
					</div>
				</div>
			</div>
		</div>
	</section>

	<!-- Payment Process -->
	<section class="min-h-screen flex items-center py-20 sm:py-32 bg-white relative border-t-2 border-black">
		<div class="container mx-auto px-4">
			<div class="max-w-2xl mx-auto space-y-12">
				<div
					class="bg-white p-6 sm:p-12 border-2 border-[#6C74FF]
					shadow-[8px_8px_0px_0px_rgba(108,116,255,1)]
					hover:translate-x-[8px] hover:translate-y-[8px] hover:shadow-none
					transition-all duration-200"
				>
					<div class="flex items-center gap-3 mb-8 sm:mb-12">
						<div class="h-0.5 w-6 bg-[#6C74FF]"></div>
						<span class="font-bold text-[#6C74FF] uppercase tracking-wider text-[10px] sm:text-xs">Payment Process</span>
						<div class="h-0.5 w-6 bg-[#6C74FF]"></div>
					</div>
					<h2 class="text-2xl sm:text-4xl font-bold text-black mb-8 sm:mb-16">The Process</h2>

					<div class="space-y-8 sm:space-y-12">
						{#each [
							{ n: '1', title: 'Pay us :D', items: ['Paypal & Solana only!'] },
							{ n: '2', title: 'Send Tokens & Channel Id', items: ['We sell tokens for $1.5', 'Make sure to have the account joined and perms', 'Ping us any time and get support'] }
						] as proc}
							<div class="text-black group relative">
								<div class="absolute -left-3 sm:-left-6 top-0 bottom-0 w-0.5 bg-[#6C74FF]/20"></div>
								<div class="flex gap-4 sm:gap-8 items-start">
									<span
										class="bg-[#6C74FF] text-white w-10 h-10 sm:w-14 sm:h-14 rounded-full flex items-center justify-center text-lg sm:text-2xl font-black shrink-0
										border-2 border-[#6C74FF]/20
										group-hover:bg-white group-hover:text-[#6C74FF] group-hover:border-[#6C74FF]
										transition-all duration-200"
									>
										{proc.n}
									</span>
									<div>
										<h3 class="text-xl sm:text-2xl font-bold mb-3 sm:mb-4">{proc.title}</h3>
										<ul class="space-y-2 text-base sm:text-lg text-black/70">
											{#each proc.items as item}
												<li>• {item}</li>
											{/each}
										</ul>
									</div>
								</div>
							</div>
						{/each}
					</div>
				</div>

				<div
					class="bg-[#6C74FF] p-8 border-2 border-black
					shadow-[8px_8px_0px_0px_rgba(0,0,0,1)]
					hover:translate-x-[8px] hover:translate-y-[8px] hover:shadow-none
					transition-all duration-200 cursor-default select-none"
				>
					<h2 class="text-3xl font-bold text-white">Voila!! It's Deployed and Running 😇</h2>
				</div>
			</div>
		</div>
	</section>

	<!-- Pricing -->
	<section id="pricing" class="min-h-screen flex flex-col justify-center bg-white relative border-t-2 border-black scroll-mt-24">
		<div class="container mx-auto px-4 sm:px-6 max-w-7xl py-20 sm:py-32">
			<div class="text-center mb-16 sm:mb-20">
				<div class="flex items-center justify-center gap-2 mb-6">
					<div class="h-1 w-12 bg-[#6C74FF]"></div>
					<span class="font-bold text-[#6C74FF] uppercase tracking-wider text-sm">Pricing</span>
					<div class="h-1 w-12 bg-[#6C74FF]"></div>
				</div>
				<h2 class="text-3xl sm:text-4xl lg:text-5xl font-bold text-black mb-4">Simple Pricing</h2>
				<p class="text-lg text-black/70 max-w-2xl mx-auto">
					Get started with our straightforward pricing plan.
				</p>
			</div>

			<div class="max-w-md mx-auto">
				<div
					class="bg-white border-2 border-black
					shadow-[8px_8px_0px_0px_rgba(0,0,0,1)]
					hover:translate-x-[8px] hover:translate-y-[8px] hover:shadow-none
					transition-all duration-200"
				>
					<div class="p-8 sm:p-12">
						<div class="flex items-center justify-center gap-2 mb-6">
							<div class="h-1 w-8 bg-[#6C74FF]"></div>
							<span class="font-bold text-[#6C74FF] uppercase tracking-wider text-sm">Plan</span>
							<div class="h-1 w-8 bg-[#6C74FF]"></div>
						</div>
						<h3 class="text-4xl sm:text-5xl font-bold text-black mb-8 text-center">$2/mo</h3>
						<ul class="space-y-4 mb-8">
							{#each ['One Server', 'Auto Bumping', '24/7 Support'] as feature}
								<li class="text-black flex items-center gap-3 text-lg">
									<span class="w-2 h-2 bg-[#6C74FF] shrink-0"></span>
									{feature}
								</li>
							{/each}
						</ul>
						<button
							onclick={() => window.open(DISCORD_URL, '_blank')}
							class="w-full py-4 px-6 font-bold text-white border-2 border-black bg-[#6C74FF]
							shadow-[4px_4px_0px_0px_rgba(0,0,0,1)]
							hover:translate-x-[4px] hover:translate-y-[4px] hover:shadow-none
							active:translate-x-[4px] active:translate-y-[4px] active:shadow-none
							transition-all duration-200 cursor-pointer"
						>
							Get Started
						</button>
					</div>
				</div>
			</div>
		</div>
	</section>

	<!-- CTA -->
	<section id="cta" class="min-h-screen flex items-center bg-[#6C74FF] relative border-t-2 border-black scroll-mt-24">
		<div class="container mx-auto px-4 sm:px-6">
			<div class="max-w-6xl mx-auto">
				<div class="flex flex-col items-start ml-0 lg:ml-32">
					<div class="space-y-6 sm:space-y-8 mb-8 sm:mb-12 text-left max-w-2xl">
						<h2 class="text-3xl sm:text-4xl lg:text-6xl font-bold leading-[1.1] tracking-tight">
							<span class="block mb-2">Ready to Grow</span>
							<span class="text-black relative inline-block">
								Your Server?
								<span class="absolute -bottom-2 left-0 w-full h-1 bg-black"></span>
							</span>
						</h2>
						<p class="text-base sm:text-lg text-white/90">
							Join our Discord community and get started in minutes.
						</p>
					</div>

					<button
						onclick={() => window.open(DISCORD_URL, '_blank')}
						class="group relative bg-black text-white border-2 border-black
						shadow-[8px_8px_0px_0px_rgba(255,255,255,0.3)] select-none cursor-pointer
						hover:translate-x-[8px] hover:translate-y-[8px] hover:shadow-none
						transition-all duration-200"
					>
						<div class="flex items-center gap-4 px-8 py-4">
							<svg class="w-8 h-8 fill-current transform transition-transform group-hover:scale-110" viewBox="0 0 24 24">
								<path d="M20.317 4.37a19.791 19.791 0 0 0-4.885-1.515a.074.074 0 0 0-.079.037c-.21.375-.444.864-.608 1.25a18.27 18.27 0 0 0-5.487 0a12.64 12.64 0 0 0-.617-1.25a.077.077 0 0 0-.079-.037A19.736 19.736 0 0 0 3.677 4.37a.07.07 0 0 0-.032.027C.533 9.046-.32 13.58.099 18.057a.082.082 0 0 0 .031.057a19.9 19.9 0 0 0 5.993 3.03a.078.078 0 0 0 .084-.028a14.09 14.09 0 0 0 1.226-1.994a.076.076 0 0 0-.041-.106a13.107 13.107 0 0 1-1.872-.892a.077.077 0 0 1-.008-.128a10.2 10.2 0 0 0 .372-.292a.074.074 0 0 1 .077-.01c3.928 1.793 8.18 1.793 12.062 0a.074.074 0 0 1 .078.01c.12.098.246.198.373.292a.077.077 0 0 1-.006.127a12.299 12.299 0 0 1-1.873.892a.077.077 0 0 0-.041.107c.36.698.772 1.362 1.225 1.993a.076.076 0 0 0 .084.028a19.839 19.839 0 0 0 6.002-3.03a.077.077 0 0 0 .032-.054c.5-5.177-.838-9.674-3.549-13.66a.061.061 0 0 0-.031-.03zM8.02 15.33c-1.183 0-2.157-1.085-2.157-2.419c0-1.333.956-2.419 2.157-2.419c1.21 0 2.176 1.096 2.157 2.42c0 1.333-.956 2.418-2.157 2.418zm7.975 0c-1.183 0-2.157-1.085-2.157-2.419c0-1.333.955-2.419 2.157-2.419c1.21 0 2.176 1.096 2.157 2.42c0 1.333-.946 2.418-2.157 2.418z"/>
							</svg>
							<span class="text-xl font-bold">Join Our Discord</span>
						</div>
					</button>
				</div>
			</div>
		</div>
	</section>

</main>
