    <template>
        <div class="min-h-screen flex items-center justify-center bg-gray-50 px-4">
            <div class="w-full max-w-sm rounded-lg bg-white p-6 text-center shadow-lg">
                <p class="text-8xl font-extrabold text-gray-800">
                    {{ error.statusCode }}
                </p>

                <p class="mt-4 text-3xl font-semibold text-gray-700">
                    Oops.
                </p>

                <p class="mt-2 text-gray-500">
                    {{ error.message }}
                </p>

                <NuxtLink to="/" class="mt-6 inline-block text-sm font-medium text-[#12b488] hover:underline">
                    Go back home
                </NuxtLink>
            </div>
        </div>
    </template>

<script setup>
defineProps({
    error: Object
})
</script>

