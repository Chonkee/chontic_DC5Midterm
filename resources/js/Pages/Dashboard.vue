<script setup>
import AuthenticatedLayout from '@/Layouts/AuthenticatedLayout.vue';
import { Head, Link, usePage } from '@inertiajs/vue3';
import PrimaryButton from '@/Components/PrimaryButton.vue';

defineProps({
    books: {
        type: Array,
        required: true,
    },
});

const page = usePage();
const user = page.props.auth.user;
</script>

<template>
    <Head title="Dashboard" />

    <AuthenticatedLayout>
        <template #header>
            <h2
                class="text-xl font-semibold leading-tight text-gray-800"
            >
                Dashboard
            </h2>
        </template>

        <div class="py-12">
            <div class="mx-auto max-w-7xl sm:px-6 lg:px-8">
                <!-- User Information Card -->
                <div class="mb-6">
                    <div class="overflow-hidden bg-white shadow-sm sm:rounded-lg">
                        <div class="p-6 text-gray-900">
                            <h3 class="text-lg font-semibold mb-4">Welcome, {{ user.name }}!</h3>
                            <div class="flex flex-col sm:flex-row gap-4 items-start sm:items-center">
                                <div>
                                    <p class="text-sm text-gray-600"><strong>Name:</strong> {{ user.name }}</p>
                                    <p class="text-sm text-gray-600"><strong>Email:</strong> {{ user.email }}</p>
                                </div>
                            </div>
                        </div>
                    </div>
                </div>

                <!-- Books Section -->
                <div>
                    <div class="flex items-center justify-between mb-4">
                        <h3 class="text-lg font-semibold text-gray-800">Library Books</h3>
                        <Link :href="route('books.create')">
                            <PrimaryButton>+ Add New Book</PrimaryButton>
                        </Link>
                    </div>

                    <div class="overflow-hidden bg-white shadow-sm sm:rounded-lg">
                        <div class="p-6 text-gray-900">
                            <div v-if="books.length === 0" class="text-center py-8">
                                <p class="text-gray-500">
                                    No books in the library yet. 
                                    <Link :href="route('books.create')" class="text-blue-500 hover:underline">
                                        Create one now!
                                    </Link>
                                </p>
                            </div>
                            <div v-else>
                                <div class="grid grid-cols-1 md:grid-cols-2 lg:grid-cols-3 gap-6">
                                    <div
                                        v-for="book in books"
                                        :key="book.id"
                                        class="bg-gradient-to-br from-blue-50 to-indigo-50 border border-gray-200 rounded-lg shadow-md p-4 hover:shadow-lg transition duration-300"
                                    >
                                        <h4 class="text-base font-bold text-gray-800 mb-2 line-clamp-2">
                                            {{ book.title }}
                                        </h4>
                                        <p class="text-gray-600 text-sm mb-1">
                                            <strong>Author:</strong> {{ book.author }}
                                        </p>
                                        <p class="text-gray-600 text-sm mb-1">
                                            <strong>ISBN:</strong> {{ book.isbn }}
                                        </p>
                                        <p class="text-gray-600 text-sm mb-3">
                                            <strong>Available:</strong>
                                            <span :class="book.available_copies > 0 ? 'text-green-600 font-bold' : 'text-red-600 font-bold'">
                                                {{ book.available_copies }}
                                            </span>
                                        </p>
                                        <div class="flex gap-2">
                                            <Link
                                                :href="route('books.edit', book.id)"
                                                class="text-xs px-2 py-1 bg-blue-500 text-white rounded hover:bg-blue-600 transition"
                                            >
                                                Edit
                                            </Link>
                                            <Link
                                                :href="route('books.show', book.id)"
                                                class="text-xs px-2 py-1 bg-gray-600 text-white rounded hover:bg-gray-700 transition"
                                            >
                                                View
                                            </Link>
                                        </div>
                                    </div>
                                </div>
                                <div class="mt-6 text-center">
                                    <Link :href="route('books.index')" class="text-blue-500 hover:underline">
                                        View all books →
                                    </Link>
                                </div>
                            </div>
                        </div>
                    </div>
                </div>
            </div>
        </div>
    </AuthenticatedLayout>
</template>

<style scoped>
.line-clamp-2 {
    display: -webkit-box;
    -webkit-line-clamp: 2;
    -webkit-box-orient: vertical;
    overflow: hidden;
}
</style>
