<script setup lang="ts">
useSeoMeta({
	title: "Map Commissions",
	description: "Commission a hand-drawn fantasy map from Ways Unseen. Learn about map styles, the commission process, and how to get in touch.",
})
</script>

<template>
    <div class="container">
        <picture>
            <source media="(max-width: 960px)" srcset="/images/commissions-banner-2-small.jpg" />
            <img src="/images/commission-banner.jpg" alt="Work in progress images" class="top-image" />
        </picture>
        <section>
            <h1>Commissions</h1>
            <p>
                If you've found your way to this page, you're probably considering commissioning me to draw your map. Thank you!
            </p>
            <p>
                The illustrations I create for my clients are typically either isometric or top-down maps, though I have created maps in other styles. If you're curious about the range of styles I employ, check out my <NuxtLink to="/past-commissions">previous commissions</NuxtLink>!
            </p>
            <p>
                If you would like to discuss further you can complete the <NuxtLink to="/Contact">contact form</NuxtLink>, email me at <a href="mailto:ways.unseen@gmail.com">ways.unseen@gmail.com</a> or drop me a message (<a href="https://bsky.app/profile/ways.unseen.bsky.social" target="_blank">Bluesky</a> or <a href="https://www.instagram.com/ways.unseen/" target="_blank">Instagram</a>).
            </p>
        </section>
        <section>
            <img src="/images/commissions-banner-3-small.jpg" alt="Work in progress image" class="small-screen-image" />
            <h2>Process</h2>
            <p>
                Here's a brief overview of how I typically handle a commission to give you an idea of what to expect if you hire me to draw a map:
            </p>
            <ol>
                <li>
                    You email me as much information as you can, outlining your ideas. The more detail you provide, the more effectively I can work towards your vision. You can send me rough sketches or reference material. If you have spotted an existing Ways Unseen illustration that you like and you think the style closely matches how you imagine the commission looking, you can let me know which one.
                </li>
                <li>
                    We will work together to progress towards an agreed understanding of what form the final illustration will take. I will provide a quote and ensure you have full awareness of the process going forward, including agreeing a timeframe for delivery.
                </li>
                <li>
                    Once the work has been agreed, a 20% deposit is payable via Paypal (or full payment can be make up-front if that is easier for you).
                </li>
                <li>
                    An initial sketch will be provided to give a general idea of layout / proportions. This is the stage at which you are able to request any changes to the layout.
                </li>
                <li>
                    If you are happy with the initial sketch, I will draw the final illustration and send you a final proof so you can see the illustration before paying the final amount. We can discuss the possibility of adjustments - some may be possible.
                </li>
                <li>
                    Once you are happy with the final illustration, any outstanding final balance will be paid via Paypal, and the final digital files will be provided.
                </li>
            </ol>
        </section>
        <section>
            <p>If you have any questions, feel free to <NuxtLink to="/Contact">get in touch</NuxtLink>!</p>
            <p><NuxtLink to="/commissions-terms">Click here</NuxtLink> to read full Terms &amp; Conditions.</p>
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
.top-image {
    width: 100%;
    display: block;
}
section {
    margin: 0 auto 2rem;
    max-width: 45rem;
}
h1,
section h2 {
    text-align: center;
}

h1 {
    color: var(--secondary-color);
    font-size: 1.5rem;
}
li {
    margin-bottom: 0.75rem;   
}

.small-screen-image {
    display: none;
    width: 100%;
    margin-bottom: 1rem;
}
@media (max-width: 959px) {
    .process-small-image {
        display: block;
    }
}
</style>
