<script setup>
import { Head, Link } from "@inertiajs/vue3";
import NavLayout from "@/Layouts/NavLayout.vue";
import Star from "vue-material-design-icons/Star.vue";
import StarHalfFull from "vue-material-design-icons/StarHalfFull.vue";

defineProps({
    course: Object,
    episodes: Array,
});

const trimLongText = (string, length) => {
    if (string.length <= length) return string;
    return string.slice(0, length).trim() + "...";
};
</script>

<template>
    <Head :title="course.title" />
    <NavLayout>
        <main class="container mx-auto px-4 py-10">
            <div class="grid grid-cols-1 md:grid-cols-3 gap-10">
                <!-- Course Overview -->
                <div class="md:col-span-2 bg-gray-900 rounded-xl p-6 shadow-lg">
                    <h2 class="text-2xl font-semibold text-white mb-4">
                        Course Overview
                    </h2>
                    <p class="text-sm text-gray-300 leading-relaxed text-justify">
                        {{ course.overview }}
                    </p>
                </div>

                <!-- Course Card -->
                <div class="bg-gray-900 rounded-xl p-6 shadow-lg">
                    <img
                        :src="course.thumbnail"
                        alt="Course Image"
                        class="w-full h-48 object-cover rounded-lg mb-4"
                    />
                    <h2 class="text-xl font-bold text-white mb-2">
                        {{ course.title }}
                    </h2>

                    <!-- Instructor -->
                    <div class="flex items-center gap-2 mb-2">
                        <img
                            class="w-9 h-9 rounded-full border border-gray-600"
                            :src="`https://picsum.photos/${course.id + 190}/300`"
                            alt="Instructor"
                        />
                        <span class="text-sm text-gray-300 font-medium">
                            {{ course.instructor }}
                        </span>
                    </div>

                    <!-- Star Ratings -->
                    <div class="flex gap-1 mb-3">
                        <Star fillColor="#FFD700" :size="18" />
                        <Star fillColor="#FFD700" :size="18" />
                        <Star fillColor="#FFD700" :size="18" />
                        <Star fillColor="#FFD700" :size="18" />
                        <StarHalfFull fillColor="#FFD700" :size="18" />
                    </div>

                    <!-- Pricing -->
                    <div class="text-lg text-gray-300 mb-4">
                        <span
                            v-if="course.orig_price > course.current_price"
                            class="text-sm text-gray-500 line-through mr-1"
                        >
                            #{{ course.orig_price }}
                        </span>
                        <span class="font-semibold text-white">
                            #{{ course.current_price }}
                        </span>
                    </div>

                    <!-- Enroll Button -->
                    <button
                        class="w-full py-2 bg-blue-600 hover:bg-blue-700 text-white font-medium rounded-lg transition duration-300"
                    >
                        Enroll Now
                    </button>
                </div>

                <!-- Episodes List -->
                <div class="md:col-span-3 bg-gray-900 rounded-xl p-6 shadow-lg">
                    <h2 class="text-2xl font-semibold text-white mb-6">
                        Episodes List
                    </h2>

                    <ul class="space-y-6">
                        <div v-for="episode in episodes" :key="episode.id">
                            <Link
                                :href="route('course.watchepisode', { id: episode.id })"
                                class="block hover:bg-gray-800 rounded-xl transition duration-300"
                            >
                                <li class="flex flex-col md:flex-row gap-4 p-4">
                                    <img
                                        class="w-full md:w-60 h-40 object-cover rounded-lg"
                                        :src="episode.episode_thumbnail"
                                        alt="Episode Thumbnail"
                                    />
                                    <div>
                                        <h3 class="text-lg font-semibold text-white mb-1">
                                            {{ episode.episode_title }}
                                        </h3>
                                        <p class="text-sm text-gray-400">
                                            {{ trimLongText(episode.episode_description, 150) }}
                                        </p>
                                    </div>
                                </li>
                            </Link>
                        </div>
                    </ul>
                </div>
            </div>
        </main>
    </NavLayout>
</template>
