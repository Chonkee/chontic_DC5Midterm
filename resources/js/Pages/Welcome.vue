<script setup>
import { Head, Link } from '@inertiajs/vue3';

defineProps({
    canLogin: {
        type: Boolean,
    },
    canRegister: {
        type: Boolean,
    },
});
</script>

<template>
    <Head title="Library Book Borrowing System" />
    <div class="min-h-screen bg-gradient-to-b from-blue-50 via-white to-gray-50">
        <!-- Navigation Header -->
        <div class="bg-white shadow-sm">
            <div class="mx-auto max-w-7xl px-6 py-4 flex items-center justify-between">
                <div class="flex items-center gap-2">
                    <div class="text-2xl">📚</div>
                    <span class="text-xl font-bold text-gray-900">Library System</span>
                </div>
                <nav class="flex gap-4">
                    <Link
                        :href="route('aboutUs')"
                        class="text-gray-700 hover:text-blue-600 font-medium transition"
                    >
                        About
                    </Link>
                    <Link
                        v-if="canLogin"
                        :href="route('login')"
                        class="text-gray-700 hover:text-blue-600 font-medium transition"
                    >
                        Login
                    </Link>
                    <Link
                        v-if="canRegister"
                        :href="route('register')"
                        class="px-4 py-2 bg-blue-600 text-white rounded-lg hover:bg-blue-700 transition font-medium"
                    >
                        Sign Up
                    </Link>
                </nav>
            </div>
        </div>

        <!-- Hero Section -->
        <div class="mx-auto max-w-7xl px-6 py-20 text-center">
            <div class="mb-8 flex justify-center">
                <svg
                    class="h-24 w-24 text-blue-600"
                    viewBox="0 0 192 192"
                    fill="none"
                    xmlns="http://www.w3.org/2000/svg"
                >
                    <!-- Left Book -->
                    <path d="M40 40C40 35.5817 43.5817 32 48 32H80V160H48C43.5817 160 40 156.418 40 152V40Z" fill="currentColor" opacity="0.8"/>
                    
                    <!-- Right Book -->
                    <path d="M112 40C112 35.5817 115.582 32 120 32H152C156.418 32 160 35.5817 160 40V152C160 156.418 156.418 160 152 160H112V40Z" fill="currentColor" opacity="0.6"/>
                    
                    <!-- Center Book (slightly taller) -->
                    <path d="M80 24C80 19.5817 83.5817 16 88 16H104C108.418 16 112 19.5817 112 24V160H80V24Z" fill="currentColor"/>
                    
                    <!-- Decorative lines -->
                    <line x1="85" y1="40" x2="107" y2="40" stroke="white" stroke-width="2" opacity="0.5"/>
                    <line x1="85" y1="60" x2="107" y2="60" stroke="white" stroke-width="2" opacity="0.5"/>
                    <line x1="85" y1="80" x2="107" y2="80" stroke="white" stroke-width="2" opacity="0.5"/>
                </svg>
            </div>
            
            <h1 class="text-5xl md:text-6xl font-bold text-gray-900 mb-6">
                Library Book<br/>Borrowing System
            </h1>
            
            <p class="text-xl md:text-2xl text-gray-600 mb-8 max-w-3xl mx-auto leading-relaxed">
                Discover a seamless way to browse, borrow, and manage books in our modern digital library.
            </p>
            
            <div class="flex flex-col sm:flex-row gap-4 justify-center mb-16">
                <Link
                    v-if="canRegister"
                    :href="route('register')"
                    class="px-8 py-4 bg-blue-600 text-white text-lg font-bold rounded-lg hover:bg-blue-700 transition shadow-lg"
                >
                    Get Started
                </Link>
                <Link
                    v-if="canLogin"
                    :href="route('login')"
                    class="px-8 py-4 bg-white text-blue-600 text-lg font-bold rounded-lg border-2 border-blue-600 hover:bg-blue-50 transition shadow-lg"
                >
                    Sign In
                </Link>
            </div>
        </div>

        <!-- Features Section -->
        <div class="bg-white py-20">
            <div class="mx-auto max-w-7xl px-6">
                <h2 class="text-4xl font-bold text-center text-gray-900 mb-16">Why Choose Our Library?</h2>
                
                <div class="grid md:grid-cols-3 gap-8">
                    <!-- Feature 1 -->
                    <div class="bg-gradient-to-br from-blue-50 to-blue-100 rounded-lg p-8 text-center">
                        <div class="text-5xl mb-4">📖</div>
                        <h3 class="text-xl font-bold text-gray-900 mb-3">Vast Collection</h3>
                        <p class="text-gray-700">
                            Browse our extensive catalog of books across multiple genres and categories.
                        </p>
                    </div>

                    <!-- Feature 2 -->
                    <div class="bg-gradient-to-br from-green-50 to-green-100 rounded-lg p-8 text-center">
                        <div class="text-5xl mb-4">🔄</div>
                        <h3 class="text-xl font-bold text-gray-900 mb-3">Easy Borrowing</h3>
                        <p class="text-gray-700">
                            Simply borrow books with a few clicks and manage your borrowing history.
                        </p>
                    </div>

                    <!-- Feature 3 -->
                    <div class="bg-gradient-to-br from-purple-50 to-purple-100 rounded-lg p-8 text-center">
                        <div class="text-5xl mb-4">👥</div>
                        <h3 class="text-xl font-bold text-gray-900 mb-3">User Friendly</h3>
                        <p class="text-gray-700">
                            Intuitive interface designed for all users to easily navigate and find books.
                        </p>
                    </div>
                </div>
            </div>
        </div>

        <!-- CTA Section -->
        <div class="bg-gradient-to-r from-blue-600 to-blue-800 py-16">
            <div class="mx-auto max-w-4xl px-6 text-center text-white">
                <h2 class="text-4xl font-bold mb-4">Ready to Start Reading?</h2>
                <p class="text-xl mb-8 opacity-90">
                    Join our community of book lovers and explore thousands of titles.
                </p>
                <Link
                    v-if="canRegister"
                    :href="route('register')"
                    class="inline-block px-8 py-4 bg-white text-blue-600 text-lg font-bold rounded-lg hover:bg-gray-100 transition shadow-lg"
                >
                    Create Your Account Now
                </Link>
            </div>
        </div>

        <!-- Footer -->
        <div class="bg-gray-900 text-gray-300 py-8">
            <div class="mx-auto max-w-7xl px-6 text-center">
                <p>© 2026 Library Book Borrowing System. All rights reserved.</p>
            </div>
        </div>
    </div>
</template>
