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
    <div
        class="group relative flex w-full flex-col justify-end gap-2 overflow-hidden rounded-3xl p-5 pb-16 text-base transition-all duration-300
               md:p-7 md:text-lg
               {project.website !== '#' || project.github !== '#' ? 'cursor-pointer hover:shadow-2xl has-focus-visible:shadow-2xl' : ''}"
    >
        <enhanced:img
            src={project.imageSrc}
            alt={project.title}
            class="absolute inset-0 -z-1 h-full w-full object-cover transition-[filter] duration-300
                   group-hover:brightness-110 group-has-focus-visible:brightness-110"
            loading="lazy"
            decoding="async"
        />

        {#if project.website !== '#' || project.github !== '#'}
            <a
                href={project.website !== '#' ? project.website : project.github}
                target="_blank"
                rel="noopener noreferrer"
                aria-label={project.title}
                class="absolute inset-0 z-1 cursor-pointer rounded-3xl focus:outline-none"
            ></a>
        {/if}

        <div
            class="bg-deepblack/80 pointer-events-none absolute inset-x-0 bottom-0 z-2 flex items-center justify-center gap-6 px-6 py-3
                   md:inset-0 md:gap-0 md:px-0 md:py-0 md:opacity-0 md:transition-opacity md:duration-300
                   md:group-hover:opacity-100 md:group-has-focus-visible:opacity-100"
        >
            {#if project.website !== '#'}
                <a
                    href={project.website}
                    target="_blank"
                    rel="noopener noreferrer"
                    class="pointer-events-auto flex flex-row items-center justify-center gap-2 transition-colors duration-300
                           md:flex-col md:self-stretch md:px-6 md:py-5 md:text-2xl
                           {project.github !== '#'
                        ? 'hover:text-accent focus-visible:text-accent flex-1'
                        : 'group-hover:text-accent group-has-focus-visible:text-accent'}"
                >
                    <Globe class="h-6 w-auto md:h-15" title="Website" />
                    Website
                </a>
            {/if}

            {#if project.website !== '#' && project.github !== '#'}
                <div class="h-6 w-0.75 rounded-full bg-white/30 md:h-[calc(100%-24rem)]"></div>
            {/if}

            {#if project.github !== '#'}
                <a
                    href={project.github}
                    target="_blank"
                    rel="noopener noreferrer"
                    class="pointer-events-auto flex flex-row items-center justify-center gap-2 transition-colors duration-300
                           md:flex-col md:self-stretch md:px-6 md:py-5 md:text-2xl
                           {project.website !== '#'
                        ? 'hover:text-accent focus-visible:text-accent flex-1'
                        : 'group-hover:text-accent group-has-focus-visible:text-accent'}"
                >
                    <SiGithub class="h-6 w-auto md:h-15" title="GitHub" />
                    GitHub
                </a>
            {/if}
        </div>

        <div
            class="to-deepblack absolute inset-0 -z-1 bg-linear-to-l from-transparent transition-opacity duration-300
                   md:group-hover:opacity-0 md:group-has-focus-visible:opacity-0"
        ></div>

        <h3
            class="text-accent pointer-events-none absolute top-5 left-5 max-w-[70%] text-4xl leading-none font-black tracking-wide transition-opacity duration-300
                   md:top-7 md:left-7 md:max-w-none md:text-6xl md:[writing-mode:vertical-rl]
                   md:group-hover:opacity-0 md:group-has-focus-visible:opacity-0"
        >
            {project.title}
        </h3>
        <p
            class="pointer-events-none mt-auto max-w-113 leading-6 transition-opacity duration-300
                   md:group-hover:opacity-0 md:group-has-focus-visible:opacity-0"
        >
            {project.desc}
        </p>
    </div>
</div>
