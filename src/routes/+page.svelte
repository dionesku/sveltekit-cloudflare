<script lang="ts">
    export async function post(context) {
        const counter = context.platform.env.COUNTER.idFromName("A");
    }
</script>

<div class="flex flex-col items-center justify-center h-screen">
    <h1 class="text-4xl font-black">Welcome to SvelteKit</h1>
    <p class="text-gray-400">Visit <a href="https://svelte.dev/docs/kit">svelte.dev/docs/kit</a> to read the documentation</p>
</div>
