<script setup lang="ts">
import { LucideChevronLeft } from "lucide-vue-next";
import { useMiniApp } from "vue-tg";

const router = useRouter();
const miniApp = useMiniApp();

const userStore = useUserStore();
const { balance } = storeToRefs(userStore);

const isLoading = ref(true);

definePageMeta({
	middleware: ["get-subjects"],
});

onMounted(() => {
	isLoading.value = false;
});
</script>

<template>
	<div class="h-screen w-full">
		<div class="flex items-center gap-2 h-[3rem] p-2 border-b">
			<div class="border rounded-full p-1" @click="router.back()">
				<LucideChevronLeft />
			</div>
			<p>Akkaunt ma'lumotlari</p>
		</div>
		<div
			class="h-[calc(100%-3rem)] flex flex-col items-center justify-start gap-2 p-5"
		>
			<!-- <p class="text-lg font-bold">Payme orqali to'lov qilish:</p>
            <div class="bg-transparent dark:bg-primary w-1/2 h-18 rounded-md" @click="navigateTo('https://payme.uz/fallback/merchant/?id=6694e98072bc9a1487f1c636', { open: { target: '_blank' }, external: true })">
                <img src="/assets/images/payme.png" alt="">
            </div> -->
			<p class="font-bold mt-4">
				Balans:
				{{ new Intl.NumberFormat("uz-Uz").format(parseInt(balance)) }}
			</p>
			<p class="font-bold">ID: {{ miniApp.initDataUnsafe.user?.id }}</p>

			<p class="text-sm italic text-center mt-2 mb-2">
    ✅Balansga o'tkazilgan kamida 100 000 so'mlik mablag' uchun
    <strong>100% bonus</strong> beriladi.
            </p>
			
			<Separator />
			<p class="text-xl font-bold">Karta orqali to'lov qilish:</p>
			<span class="font-bold font-mono">9860 1606 3300 9842</span>
			<span class="text-sm">(I. Yo'ldashev)</span>
			<span>
				Chekni
				<a
					class="font-bold text-blue-500"
					href="https://t.me/astron_corp"
					>@astron_corp</a
				>
				ga yuboring.
			</span>
			<p class="text-sm italic text-center mt-4">
    ❗️Balansga o'tkazilgan mablag' qaytarilmaydi,
    boshqa foydalanuvchi balansiga ham o'tkazilmaydi.
    Faqat o'zingiz uchun ilovada foydalanasiz.
          </p>
		</div>
	</div>
</template>
