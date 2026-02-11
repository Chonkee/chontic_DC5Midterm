<script setup>
import AuthenticatedLayout from '@/Layouts/AuthenticatedLayout.vue';
import { Head } from '@inertiajs/vue3';
</script>

<template>
    <Head title="About" />

    <AuthenticatedLayout>
        <template #header>
            <h2
                class="text-xl font-semibold leading-tight text-gray-800"
            >
                About Library System
            </h2>
        </template>

        <div class="py-12">
            <div class="mx-auto max-w-4xl sm:px-6 lg:px-8">
                <div class="overflow-hidden bg-white shadow-sm sm:rounded-lg">
                    <div class="p-6 text-gray-900 space-y-6">
                        <!-- About Section -->
                        <div>
                            <h3 class="text-2xl font-bold mb-4">About Our Library System</h3>
                            <p class="text-gray-700 leading-relaxed mb-4">
                                Welcome to the modern Library Book Borrowing System. This application is designed to streamline 
                                the process of managing books and borrowing records in a library setting.
                            </p>
                            <p class="text-gray-700 leading-relaxed">
                                Whether you're looking to explore our collection of books or manage your borrowing history, 
                                our intuitive interface makes it simple and enjoyable.
                            </p>
                        </div>

                        <!-- Features Section -->
                        <div class="border-t pt-6">
                            <h3 class="text-2xl font-bold mb-4">Key Features</h3>
                            <div class="grid grid-cols-1 md:grid-cols-2 gap-6">
                                <div class="bg-blue-50 p-4 rounded-lg">
                                    <h4 class="font-bold text-blue-900 mb-2">📚 Book Management</h4>
                                    <p class="text-gray-700 text-sm">
                                        Browse, search, and manage our comprehensive book catalog.
                                    </p>
                                </div>
                                <div class="bg-green-50 p-4 rounded-lg">
                                    <h4 class="font-bold text-green-900 mb-2">🔄 Easy Borrowing</h4>
                                    <p class="text-gray-700 text-sm">
                                        Borrow books with just a few clicks and track your borrowing history.
                                    </p>
                                </div>
                                <div class="bg-purple-50 p-4 rounded-lg">
                                    <h4 class="font-bold text-purple-900 mb-2">👤 User Friendly</h4>
                                    <p class="text-gray-700 text-sm">
                                        Simple and intuitive interface designed for all users.
                                    </p>
                                </div>
                                <div class="bg-orange-50 p-4 rounded-lg">
                                    <h4 class="font-bold text-orange-900 mb-2">📊 Track Records</h4>
                                    <p class="text-gray-700 text-sm">
                                        Keep detailed records of all borrowing and returning activities.
                                    </p>
                                </div>
                            </div>
                        </div>

                        <!-- Technology Section -->
                        <div class="border-t pt-6">
                            <h3 class="text-2xl font-bold mb-4">Built With Modern Technology</h3>
                            <div class="bg-gray-50 p-6 rounded-lg">
                                <ul class="space-y-2 text-gray-700">
                                    <li class="flex gap-2">
                                        <span class="font-bold text-blue-600">▸</span>
                                        <span><strong>Laravel 11:</strong> A robust PHP framework for backend development</span>
                                    </li>
                                    <li class="flex gap-2">
                                        <span class="font-bold text-blue-600">▸</span>
                                        <span><strong>Vue 3:</strong> Modern JavaScript framework for interactive UI</span>
                                    </li>
                                    <li class="flex gap-2">
                                        <span class="font-bold text-blue-600">▸</span>
                                        <span><strong>Inertia.js:</strong> Bridge between Laravel backend and Vue frontend</span>
                                    </li>
                                    <li class="flex gap-2">
                                        <span class="font-bold text-blue-600">▸</span>
                                        <span><strong>Tailwind CSS:</strong> Utility-first CSS for beautiful, responsive design</span>
                                    </li>
                                    <li class="flex gap-2">
                                        <span class="font-bold text-blue-600">▸</span>
                                        <span><strong>MySQL:</strong> Reliable relational database</span>
                                    </li>
                                </ul>
                            </div>
                        </div>
                    </div>
                </div>
            </div>
        </div>
    </AuthenticatedLayout>
</template>
