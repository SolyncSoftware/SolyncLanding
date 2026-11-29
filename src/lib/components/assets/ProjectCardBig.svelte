<script>
    import rs from 'rune-scroller';

    let { project } = $props();

    import { SiGithub } from '@icons-pack/svelte-simple-icons';
    import { Globe } from '@lucide/svelte';
</script>

<div
    class="z-1 flex min-h-150 rounded-4xl text-white shadow-xl/4"
    use:rs={{ animation: 'fade-up', duration: 800, repeat: false, delay: 0, offset: 0 }}
>
    <div class="group relative flex w-full flex-col justify-end gap-2 overflow-hidden rounded-3xl p-5 pb-16 text-base md:p-7 md:text-lg">
        <enhanced:img
            src={project.imageSrc}
            alt={project.title}
            class="absolute inset-0 -z-1 h-full w-full object-cover"
            loading="lazy"
            decoding="async"
        />

        <div
            class="bg-deepblack/80 absolute inset-x-0 bottom-0 z-1 flex items-center justify-center gap-6 px-6 py-3
                   md:inset-0 md:gap-3 md:px-30 md:py-5 md:opacity-0 md:transition-opacity md:duration-300
                   md:group-focus-within:opacity-100 md:group-hover:opacity-100
                   {project.website !== '#' && project.github !== '#' ? 'md:justify-between' : 'md:justify-center'}"
        >
            {#if project.website !== '#'}
                <a
                    href={project.website}
                    target="_blank"
                    rel="noopener noreferrer"
                    class="hover:text-accent flex flex-row items-center gap-2 transition-colors md:flex-col md:text-2xl"
                >
                    <Globe class="h-6 w-auto md:h-15" title="Website" />
                    Website
                </a>
            {/if}

            {#if project.website !== '#' && project.github !== '#'}
                <div class="h-6 w-0.75 rounded-full bg-white/30 md:h-full"></div>
            {/if}

            {#if project.github !== '#'}
                <a
                    href={project.github}
                    target="_blank"
                    rel="noopener noreferrer"
                    class="hover:text-accent flex flex-row items-center gap-2 transition-colors md:flex-col md:text-2xl"
                >
                    <SiGithub class="h-6 w-auto md:h-15" title="GitHub" />
                    GitHub
                </a>
            {/if}
        </div>

        <div
            class="to-deepblack absolute inset-0 -z-1 bg-linear-to-l from-transparent transition-opacity duration-300 md:group-focus-within:opacity-0 md:group-hover:opacity-0"
        ></div>

        <h3
            class="text-accent pointer-events-none absolute top-5 left-5 max-w-[70%] text-4xl leading-none font-black tracking-wide transition-opacity duration-300
                   md:top-7 md:left-7 md:max-w-none md:text-6xl md:[writing-mode:vertical-rl]
                   md:group-focus-within:opacity-0 md:group-hover:opacity-0"
        >
            {project.title}
        </h3>
        <p
            class="pointer-events-none mt-auto max-w-113 leading-6 transition-opacity duration-300
                   md:group-focus-within:opacity-0 md:group-hover:opacity-0"
        >
            {project.desc}
        </p>
    </div>
</div>
