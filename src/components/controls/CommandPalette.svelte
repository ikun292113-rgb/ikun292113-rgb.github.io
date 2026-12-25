<script lang="ts">
	import Icon from "@/components/common/Icon.svelte";
	import { DARK_MODE, LIGHT_MODE } from "@/constants/constants";
	import { getStoredTheme, setTheme } from "@/utils/setting-utils";
	import { getPostUrlBySlug, url as withBase } from "@/utils/url-utils";
	import { onMount, tick } from "svelte";

	interface PostMeta {
		id: string;
		title: string;
		description: string;
		publishedDate: string;
		category: string;
		password: boolean;
	}

	interface PaletteItem {
		id: string;
		group: string;
		label: string;
		sub?: string;
		icon: string;
		keywords?: string;
		run: () => void;
	}

	let open = $state(false);
	let query = $state("");
	let selected = $state(0);
	let copied = $state(false);
	let placeholderText = $state("输入命令或搜索文章…");
	let posts = $state<PostMeta[]>([]);
	let inputEl = $state<HTMLInputElement | undefined>(undefined);
	let listEl = $state<HTMLDivElement | undefined>(undefined);

	function go(href: string) {
		window.location.href = href;
	}

	function toggleTheme() {
		const next = getStoredTheme() === DARK_MODE ? LIGHT_MODE : DARK_MODE;
		setTheme(next);
	}

	async function copyLink() {
		try {
			await navigator.clipboard.writeText(window.location.href);
			copied = true;
			setTimeout(() => (copied = false), 1800);
		} catch {
			// 剪贴板不可用时静默忽略
		}
	}

	function randomPost() {
		if (posts.length === 0) return;
		const post = posts[Math.floor(Math.random() * posts.length)];
		go(getPostUrlBySlug(post.id));
	}

	const staticItems: PaletteItem[] = [
		{ id: "cmd-home", group: "导航", label: "首页", icon: "material-symbols:home-rounded", run: () => go(withBase("/")) },
		{ id: "cmd-archive", group: "导航", label: "归档", icon: "material-symbols:archive", run: () => go(withBase("/archive/")) },
		{ id: "cmd-categories", group: "导航", label: "分类", icon: "material-symbols:folder-open-rounded", run: () => go(withBase("/categories/")) },
		{ id: "cmd-tags", group: "导航", label: "标签", icon: "material-symbols:tag-rounded", run: () => go(withBase("/tags/")) },
		{ id: "cmd-series", group: "导航", label: "系列", icon: "material-symbols:layers", run: () => go(withBase("/series/")) },
		{ id: "cmd-about", group: "导航", label: "关于我", icon: "material-symbols:person", run: () => go(withBase("/about/")) },
		{ id: "cmd-search", group: "导航", label: "搜索页", icon: "material-symbols:search", run: () => go(withBase("/search/")) },
		{ id: "cmd-theme", group: "操作", label: "切换亮色 / 暗色主题", icon: "material-symbols:brightness-auto-outline-rounded", run: toggleTheme },
		{ id: "cmd-settings", group: "操作", label: "打开显示设置", sub: "主题色 · 布局 · 卡片", icon: "material-symbols:palette-outline", run: () => document.getElementById("display-settings-switch")?.click() },
		{ id: "cmd-random", group: "操作", label: "随机读一篇文章", icon: "material-symbols:shuffle", run: randomPost },
		{ id: "cmd-copy", group: "操作", label: "复制当前页面链接", icon: "material-symbols:content-copy", run: copyLink },
		{ id: "cmd-rss", group: "操作", label: "RSS 订阅", icon: "material-symbols:rss-feed", run: () => go(withBase("/rss/")) },
		{ id: "cmd-top", group: "操作", label: "回到顶部", icon: "material-symbols:arrow-upward-rounded", run: () => window.scrollTo({ top: 0, behavior: "smooth" }) },
	];

	let postItems = $derived<PaletteItem[]>(
		posts.map((post) => ({
			id: `post-${post.id}`,
			group: "文章",
			label: post.title,
			sub: `${post.category || "未分类"} · ${post.publishedDate}`,
			icon: "material-symbols:article",
			keywords: post.description,
			run: () => go(getPostUrlBySlug(post.id)),
		})),
	);

	let filtered = $derived.by(() => {
		const q = query.trim().toLowerCase();
		if (!q) return [...staticItems, ...postItems.slice(0, 5)];
		return [...staticItems, ...postItems].filter((item) =>
			`${item.label} ${item.sub ?? ""} ${item.keywords ?? ""}`.toLowerCase().includes(q),
		);
	});

	let safeSelected = $derived(Math.min(selected, Math.max(filtered.length - 1, 0)));

	async function openPalette() {
		document.querySelector<HTMLButtonElement>(".mobile-menu-close")?.click();
		query = "";
		selected = 0;
		open = true;
		await tick();
		inputEl?.focus();
	}

	function closePalette() {
		open = false;
	}

	function moveSelection(delta: number) {
		const len = filtered.length;
		if (len === 0) return;
		selected = (safeSelected + delta + len) % len;
		requestAnimationFrame(() => {
			listEl?.querySelector<HTMLElement>(`[data-index="${selected}"]`)?.scrollIntoView({ block: "nearest" });
		});
	}

	function runItem(item: PaletteItem | undefined) {
		if (!item) return;
		closePalette();
		item.run();
	}

	onMount(() => {
		const hour = new Date().getHours();
		const hello =
			hour < 5
				? "夜深了"
				: hour < 9
					? "早上好"
					: hour < 12
						? "上午好"
						: hour < 14
							? "中午好"
							: hour < 18
								? "下午好"
								: "晚上好";
		placeholderText = `${hello}，想做点什么？`;

		fetch(withBase("/api/allPostMeta.json"))
			.then((res) => (res.ok ? res.json() : []))
			.then((data) => {
				if (Array.isArray(data)) posts = data;
			})
			.catch(() => {});

		const onKeydown = (e: KeyboardEvent) => {
			if ((e.metaKey || e.ctrlKey) && !e.altKey && e.key.toLowerCase() === "k") {
				e.preventDefault();
				if (open) closePalette();
				else openPalette();
				return;
			}
			if (!open) return;
			if (e.key === "Escape") {
				e.preventDefault();
				closePalette();
			} else if (e.key === "ArrowDown") {
				e.preventDefault();
				moveSelection(1);
			} else if (e.key === "ArrowUp") {
				e.preventDefault();
				moveSelection(-1);
			} else if (e.key === "Enter") {
				e.preventDefault();
				runItem(filtered[safeSelected]);
			}
		};

		const onClick = (e: MouseEvent) => {
			const target = e.target as HTMLElement | null;
			if (target?.closest("[data-open-command-palette]")) {
				e.preventDefault();
				if (open) closePalette();
				else openPalette();
			}
		};

		window.addEventListener("keydown", onKeydown);
		document.addEventListener("click", onClick);
		return () => {
			window.removeEventListener("keydown", onKeydown);
			document.removeEventListener("click", onClick);
		};
	});
</script>

{#if open}
	<div class="fixed inset-0 z-[1300] flex items-start justify-center px-4">
		<button
			type="button"
			class="absolute inset-0 h-full w-full cursor-default bg-black/40 backdrop-blur-sm"
			aria-label="关闭快捷菜单"
			onclick={closePalette}
		></button>
		<div
			class="cmdk-pop relative mt-[12vh] w-full max-w-xl overflow-hidden rounded-2xl border border-white/60 bg-(--card-bg) shadow-2xl backdrop-blur-2xl backdrop-saturate-150 dark:border-white/10"
			role="dialog"
			aria-modal="true"
			aria-label="快捷菜单"
		>
			<div class="flex items-center gap-2 border-b border-(--line-divider) px-4">
				<Icon icon="material-symbols:search" class="text-[1.25rem] text-black/35 dark:text-white/35" />
				<input
					bind:this={inputEl}
					bind:value={query}
					oninput={() => (selected = 0)}
					type="text"
					placeholder={placeholderText}
					aria-label="快捷菜单搜索"
					class="h-12 w-full bg-transparent text-base outline-0 placeholder:text-black/35 dark:placeholder:text-white/35"
				/>
				<kbd class="rounded border border-(--line-divider) px-1.5 py-0.5 font-mono text-[11px] text-black/40 dark:text-white/40">esc</kbd>
			</div>

			<div bind:this={listEl} class="max-h-[52vh] overflow-y-auto p-2">
				{#if filtered.length === 0}
					<p class="px-3 py-6 text-center text-sm text-black/45 dark:text-white/45">没有找到匹配的命令或文章</p>
				{:else}
					{#each filtered as item, i (item.id)}
						{#if i === 0 || filtered[i - 1].group !== item.group}
							<div class="px-3 pb-1 pt-3 text-xs font-medium text-black/45 dark:text-white/45">{item.group}</div>
						{/if}
						<button
							type="button"
							data-index={i}
							class="cmdk-item flex w-full items-center gap-3 rounded-xl px-3 py-2 text-left transition-colors"
							class:cmdk-active={i === safeSelected}
							onclick={() => runItem(item)}
							onmouseenter={() => (selected = i)}
						>
							<Icon icon={item.icon} class="shrink-0 text-[1.15rem] text-black/55 dark:text-white/60" />
							<span class="min-w-0 flex-1 truncate text-sm font-medium">{item.label}</span>
							{#if item.sub}
								<span class="shrink-0 text-xs text-black/40 dark:text-white/40">{item.sub}</span>
							{/if}
						</button>
					{/each}
				{/if}
			</div>

			<div class="flex items-center justify-between border-t border-(--line-divider) px-4 py-2 text-xs text-black/45 dark:text-white/45">
				<span>↑↓ 选择 · Enter 执行 · Esc 关闭</span>
				<span class="font-mono">Ctrl / ⌘ + K</span>
			</div>
		</div>
	</div>
{/if}

{#if copied}
	<div class="fixed bottom-6 left-1/2 z-[1400] -translate-x-1/2 rounded-full bg-neutral-800 px-4 py-2 text-sm text-white shadow-lg">链接已复制</div>
{/if}

<style>
	.cmdk-active {
		background-color: var(--btn-plain-bg-hover);
		color: var(--primary);
	}

	.cmdk-active :global(svg) {
		color: var(--primary);
	}
</style>
