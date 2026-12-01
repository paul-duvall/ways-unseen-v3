<script setup lang="ts">
import creationsData from "~/data/creations.json"

useSeoMeta({
	title: "Creations",
	description: "Explore Ways Unseen tabletop games, fantasy maps, and resources, with links to digital and UK physical editions.",
})

interface Creation {
	id: string
	title: string
	blurb: string
	category: string
	page?: string
}

const creations = creationsData as Creation[]

type CreationFilter = "all" | "games" | "maps" | "resources"

const route = useRoute()

// A single selected category keeps the filter mutually exclusive.
const selectedFilter = ref<CreationFilter>(route.query.filter === "games" ? "games" : "all")

watch(() => route.query.filter, (filter) => {
	selectedFilter.value = filter === "games" ? "games" : "all"
})

// Computed filtered creations based on checkbox states
const filteredCreations = computed(() => {
	return creations.filter((creation) => {
		return selectedFilter.value === "all" || creation.category === selectedFilter.value
	})
})
</script>

<template>
	<div class="container">
		<section>
			<h1>Creations</h1>
			<div class="filter-section">
				<label class="filter-option">
					<input
						v-model="selectedFilter"
						value="all"
						name="creation-filter"
						type="radio"
					>
					<span>All</span>
				</label>
				<label class="filter-option">
					<input
						v-model="selectedFilter"
						value="maps"
						name="creation-filter"
						type="radio"
					>
					<span>Featuring maps</span>
				</label>
				<label class="filter-option">
					<input
						v-model="selectedFilter"
						value="games"
						name="creation-filter"
						type="radio"
					>
					<span>Solo games</span>
				</label>
				<label class="filter-option">
					<input
						v-model="selectedFilter"
						value="resources"
						name="creation-filter"
						type="radio"
					>
					<span>Other products</span>
				</label>
			</div>

			<p v-if="selectedFilter === 'all'" class="intro">
				I have created a range of tabletop resources and solo games, available digitally, many featuring my maps and illustrations. Explore below and click through to itch.io or drivethrurpg if you'd like to find out more about any of them or to purchase a copy!
			</p>
			<p v-else-if="selectedFilter === 'maps'" class="intro">
				The following products heavily feature my maps. They range from the D12 zines - where the maps are complemented by Lexikonical's whimsical narrative flavour text and random tables - to the map packs, which put the maps front and centre.
			</p>
			<p v-else-if="selectedFilter === 'games'" class="intro">
				I'm also a lover of solo gaming and regularly play them on my YouTube channel, The Lone Adventurer! I've also created some games of my own: Village Emporium, a cosy roll-and-write, and New York Zombies, a fast-paced push-your-luck zombie RPG.
			</p>
			<p v-else class="intro">
				Other items I've worked on include The Notice Board Kit, which provides components that can be used to create an adventure notice board, and Ruined Words, a fantasy/folk fiction zine that features a map I drew.
			</p>
			<p class="intro delivery-note">
				Some items are available for delivery within the UK - see individual product pages (or <NuxtLink to="/uk-orders">click here</NuxtLink> for the sales form).
			</p>

			<div>
				<div
					v-if="filteredCreations.length === 0"
					class="status-message"
				>
					No creations found in this category.
				</div>

				<TransitionGroup
					v-else
					name="card-list"
					tag="div"
					class="creations-grid"
				>
					<NuxtLink
						v-for="creation in filteredCreations"
						:key="creation.id"
						:to="creation.page ?? `/creations/${creation.id}`"
						class="creation-card"
					>
						<img
							:src="`/images/creations/${creation.id}/thumbnail.png`"
							:alt="creation.title"
							class="creation-image"
						>
						<div class="card-content">
							<h3 class="creation-title">{{ creation.title }}</h3>
							<p class="creation-blurb">{{ creation.blurb }}</p>
						</div>
					</NuxtLink>
				</TransitionGroup>
			</div>
		</section>
	</div>
</template>

<style scoped>
.container {
  background-color: var(--primary-color-dark);
  padding: 2rem;
}

@media (max-width: 768px) {
  .container {
    padding: 1rem;
  }
}

h1 {
  text-align: center;
  color: var(--secondary-color);
  font-size: 1.5rem;
  margin-bottom: 1rem;
}

section {
  margin: 0 auto;
  max-width: 60rem;
}

.intro {
  text-align: center;
  margin: 0 auto 2rem;
  max-width: 45rem;
}

.delivery-note {
  border: 2px dashed white;
  padding: 10px;
  max-width: 32rem;
}

.filter-section {
  display: flex;
  flex-wrap: nowrap;
  gap: 1.5rem;
  margin: 0 auto 2rem;
  padding: 1rem;
  background-color: var(--primary-color-darker);
  border-radius: 0.5rem;
  justify-content: center;
  width: fit-content;
  max-width: 100%;
}

.filter-option {
  display: flex;
  align-items: center;
  gap: 0.5rem;
  cursor: pointer;
  font-size: 1rem;
  color: var(--text-color);
}

.filter-option input[type="radio"] {
  cursor: pointer;
  width: 1.1rem;
  height: 1.1rem;
  accent-color: var(--secondary-color);
}

.filter-option:hover span {
  color: var(--primary-color-lightest);
}

@media (max-width: 768px) {
  .filter-section {
    flex-direction: column;
    align-items: flex-start;
    gap: 0.5rem;
  }
}

.status-message {
  text-align: center;
  padding: 2rem;
  font-size: 1.1rem;
}

.status-message.error {
  color: var(--secondary-color);
}

.creations-grid {
  display: grid;
  grid-template-columns: repeat(4, 1fr);
  gap: 1.25rem;
  margin-top: 1.5rem;
}

@media (max-width: 1100px) {
  .creations-grid {
    grid-template-columns: repeat(2, 1fr);
  }
}

@media (max-width: 1023px) {
  .creations-grid {
    grid-template-columns: repeat(2, 1fr);
  }
}

@media (max-width: 768px) {
  .creations-grid {
    grid-template-columns: 1fr;
    gap: 1.5rem;
  }
}

.creation-card {
  background-color: var(--primary-color-darker);
  border-radius: 0.5rem;
  padding: 0;
  display: flex;
  flex-direction: column;
  transition: border 0.2s ease;
  overflow: hidden;
  width: 100%;
  max-width: 20rem;
  margin: 0 auto;
  text-decoration: none;
  border: 2px solid transparent;
  color: var(--text-color);
}

.creation-card:hover {
  border: 2px solid var(--secondary-color);
}

.creation-image {
  width: 100%;
  height: auto;
  display: block;
  margin-bottom: 0;
}

.card-content {
  padding: 0.75rem;
  display: flex;
  flex-direction: column;
  flex-grow: 1;
}

.creation-title {
  margin-top: 0;
  margin-bottom: 0.5rem;
  font-size: 1.1rem;
  color: var(--primary-color-lightest);
}

.creation-blurb {
  flex-grow: 1;
  margin-bottom: 0.75rem;
  line-height: 1.5;
  font-size: 0.9rem;
  color: var(--text-color);
}

/* Card list transition animations */
.card-list-enter-active {
  transition: opacity 0.3s ease-out;
}

.card-list-leave-active {
  transition: opacity 0.2s ease-in;
}

.card-list-enter-from {
  opacity: 0;
}

.card-list-leave-to {
  opacity: 0;
}
</style>
