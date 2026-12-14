<template>
    <div id="top" class="landing-page landing-page--workshop">
        <header class="site-header" :class="{ 'site-header--scrolled' : isScrolled }">
            <div class="shell site-header__inner">
                <BrandLogo />

                <nav class="desktop-nav" aria-label="Основная навигация">
                    <a href="#connections">Почему Klick</a>
                    <a href="#possibilities">Возможности</a>
                    <a href="#lesson-journey">Как это работает</a>
                    <a href="#student-space">Для ученика</a>
                    <!-- <a href="#start">Что дальше</a> -->
                    <a :href="legalUrl">Правовая информация</a>
                </nav>

                <a class="button button--small button--dark" :href="registrationUrl">
                    Регистрация
                    <IconArrowUpRight :size="16" />
                </a>

                <button
                    type="button"
                    class="mobile-menu-toggle"
                    :class="{ 'mobile-menu-toggle--open' : isMobileMenuOpen }"
                    :aria-expanded="isMobileMenuOpen"
                    aria-controls="mobile-site-nav"
                    :aria-label="isMobileMenuOpen ? 'Закрыть меню' : 'Открыть меню'"
                    @click="isMobileMenuOpen = !isMobileMenuOpen"
                >
                    <IconX v-if="isMobileMenuOpen" :size="22" />
                    <IconMenu v-else :size="22" />
                </button>

                <nav
                    id="mobile-site-nav"
                    class="mobile-site-nav"
                    :class="{ 'mobile-site-nav--open' : isMobileMenuOpen }"
                    aria-label="Мобильная навигация"
                >
                    <a href="#connections" @click="closeMobileMenu"><span>01</span>Почему Klick</a>
                    <a href="#possibilities" @click="closeMobileMenu"><span>02</span>Возможности</a>
                    <a href="#lesson-journey" @click="closeMobileMenu"><span>03</span>Как это работает</a>
                    <a href="#student-space" @click="closeMobileMenu"><span>04</span>Для ученика</a>
                    <a :href="legalUrl" @click="closeMobileMenu"><span>05</span>Правовая информация</a>
                </nav>
            </div>
        </header>

        <main>
            <section id="hero" class="hero section-pad">
                <span class="section-watermark" aria-hidden="true">klick</span>
                <div class="hero-orb hero-orb--left"></div>
                <div class="hero-orb hero-orb--right"></div>
                <div class="hero-ink-splat" aria-hidden="true"><span></span><span></span><span></span></div>
                <div class="shell hero__content">
                    <div class="hero__copy">
                        <div class="eyebrow"><IconSparkles :size="15" /> Мастерская преподавателя</div>
                        <h1 aria-label="Преподавание в один клик">
                            <span class="hero__title-main">Преподавание</span>
                            <span class="hero__title-signature"><i>в один</i><b>клик</b></span>
                        </h1>
                        <p class="hero__lead">
                            Ведите расписание, выдавайте задания и отмечайте полученные оплаты в одном месте.
                        </p>
                        <p class="hero__annotation" aria-hidden="true">прямой путь от первого урока до результата</p>
                        <div class="hero__actions">
                            <a class="button button--accent" :href="registrationUrl">
                                Бесплатная регистрация
                                <IconArrowRight :size="18" />
                            </a>
                            <a class="button button--ghost" href="#possibilities">
                                Возможности
                                <IconArrowDown :size="17" />
                            </a>
                        </div>
                        <ul class="hero__proof" aria-label="Ключевые преимущества">
                            <li><span class="trust-pin" aria-hidden="true"></span> Преподавателям от 18 лет</li>
                            <li><span class="trust-pin" aria-hidden="true"></span> Ученикам с 14 лет по приглашению</li>
                            <li><span class="trust-pin" aria-hidden="true"></span> Для компьютера</li>
                        </ul>
                    </div>

                    <div class="hero__visual">
                        <div class="workshop-sticker workshop-sticker--lesson" aria-hidden="true">первый<br><b>урок</b></div>
                        
                        <div class="workshop-pencil" aria-hidden="true"></div>
                        <article class="demo-gateway">
                            <span class="demo-gateway__drop demo-gateway__drop--one"></span>
                            <span class="demo-gateway__drop demo-gateway__drop--two"></span>
                            <header><span>С чего начать</span></header>
                            <div class="demo-gateway__body">
                                <div class="demo-gateway__brand" aria-label="Klick">
                                    <BrandMark />
                                    <span aria-hidden="true">Klick</span>
                                </div>
                                <span class="demo-gateway__label">Для преподавателя</span>
                                <h2>Запланируйте<br>первое занятие</h2>
                                <p>Зарегистрируйтесь бесплатно и подтвердите почту. Затем настройте расписание.</p>
                                <ul>
                                    <li><span class="trust-pin" aria-hidden="true"></span> Заполните профиль</li>
                                    <li><span class="trust-pin" aria-hidden="true"></span> Добавьте ученика</li>
                                    <li><span class="trust-pin" aria-hidden="true"></span> Выберите время урока</li>
                                </ul>
                            </div>
                            <footer>
                                <a
                                    class="demo-gateway__footer-link"
                                    :href="registrationUrl"
                                >
                                    <span>Зарегистрироваться бесплатно</span>
                                    <span class="demo-gateway__footer-icon" aria-hidden="true">
                                        <IconArrowRight :size="18" />
                                    </span>
                                </a>
                            </footer>
                        </article>
                    </div>
                </div>

                <a
                    class="hero__scroll-cue"
                    href="#connections"
                    aria-label="Перейти к следующему разделу"
                >
                    <span aria-hidden="true">
                        <IconArrowDown :size="24" />
                    </span>
                </a>
            </section>

            <IntegrationTangle />

            <section id="possibilities" class="section-pad features-section">
                <span class="section-watermark" aria-hidden="true">klick</span>
                <div class="shell">
                    <div class="section-heading">
                        <div>
                            <span class="section-kicker">Для репетиторов</span>
                            <h2>Инструменты для занятий</h2>
                        </div>
                        <p>
                            Выберите раздел, чтобы посмотреть примеры расписания, заданий и материалов.
                        </p>
                    </div>

                    <CapabilityShowcase />
                </div>
            </section>

            <LessonJourney />

            <RoleWorkspace />

            <section id="system" class="section-pad principles-section">
                <div class="shell">
                    <div class="section-heading section-heading--center">
                        <div>
                            <span class="section-kicker">Удобная система</span>
                            <h2>Сделано вокруг реальной работы преподавателя</h2>
                        </div>
                    </div>
                    <div class="principles-grid">
                        <article v-for="principle in principles" :key="principle.title">
                            <span><component :is="principle.icon" :size="21" /></span>
                            <h3>{{ principle.title }}</h3>
                            <p>{{ principle.text }}</p>
                        </article>
                    </div>
                </div>
            </section>

            <section id="start" class="section-pad start-section">
                <span class="section-watermark" aria-hidden="true">klick</span>
                <div class="shell">
                    <div class="start-heading">
                        <span class="section-kicker">Перейти проще, чем кажется</span>
                        <h2>Не нужно переносить<br>всю работу за один день</h2>
                        <p>Начните с расписания и учеников. Подключайте остальные инструменты тогда, когда они действительно понадобятся.</p>
                    </div>
                    <ol class="start-steps">
                        <li v-for="(step,index) in startSteps" :key="step.title"><span>{{index+1}}</span><div><small>{{step.note}}</small><h3>{{step.title}}</h3><p>{{step.text}}</p></div></li>
                    </ol>
                    <div class="trust-note"><span class="trust-pin"></span><div><b>Кто может зарегистрироваться</b><p>Преподаватели могут зарегистрироваться с 18 лет, ученики с 14 лет — по приглашению преподавателя. Для детей младше 14 лет регистрация пока недоступна.</p></div><a class="button button--ghost" :href="legalUrl">Правовая информация <IconArrowRight :size="16" /></a></div>
                </div>
            </section>

            <!-- <FutureRoadmap /> -->

            <section id="final" class="final-cta section-pad">
                <!-- <span class="section-watermark" aria-hidden="true">klick</span> -->
                <div class="shell final-cta__card">
                    <div class="final-cta__spark final-cta__spark--one"></div>
                    <div class="final-cta__spark final-cta__spark--two"></div>
                    <span class="eyebrow eyebrow--dark"><IconSparkles :size="15" /> Меньше рутины между уроками</span>
                    <h2>Соберите преподавание<br>в одном Klick</h2>
                    <p>Начните с расписания и учеников. Остальные инструменты уже будут рядом, когда понадобятся.</p>
                    <div class="final-actions">
                    <a class="button button--accent button--large" :href="registrationUrl">
                        Бесплатная регистрация
                        <IconArrowRight :size="18" />
                    </a>
                    <a class="button button--ghost button--large" :href="loginUrl">Войти</a>
                    </div>
                </div>
            </section>
        </main>

        <footer class="site-footer">
            <span class="site-footer__thread" aria-hidden="true"></span>
            <span class="site-footer__scribble" aria-hidden="true">всё для урока — рядом ↗</span>
            <div class="shell site-footer__main">
                <div class="site-footer__brand-card">
                    <span class="site-footer__pin" aria-hidden="true"></span>
                    <BrandLogo />
                    <p>Рабочее пространство для репетиторов и онлайн-преподавателей.</p>
                    <small>Преподавание — в один клик</small>
                </div>

                <div class="site-footer__map">
                    <span>Карта мастерской</span>
                    <nav aria-label="Навигация в подвале">
                        <a href="#connections"><small>01</small> Почему Klick</a>
                        <a href="#possibilities"><small>02</small> Возможности</a>
                        <a href="#lesson-journey"><small>03</small> Как это работает</a>
                        <a href="#student-space"><small>04</small> Для ученика</a>
                        <a :href="legalUrl"><small>05</small> Правовая информация</a>
                        <!-- <a href="#start"><small>05</small> Что дальше</a> -->
                    </nav>
                </div>

                <div class="site-footer__demo-card">
                    <span>Бесплатная регистрация</span>
                    <h3>Начните с расписания</h3>
                    <p>Зарегистрируйтесь с компьютера и подтвердите адрес электронной почты.</p>
                    <a :href="registrationUrl">Зарегистрироваться бесплатно <IconArrowUpRight :size="17" /></a>
                </div>
            </div>
            <div class="shell site-footer__bottom">
                <span>© {{ currentYear }} Klick</span>
                <span>Сделано для тех, кто учит и обучается</span>
                <a href="#top">Наверх <span aria-hidden="true">↑</span></a>
            </div>
        </footer>
    </div>
</template>

<script setup lang="ts">
    import {
        ArrowRight as IconArrowRight,
        ArrowDown as IconArrowDown,
        ArrowUpRight as IconArrowUpRight,
        Bell as IconBell,
        BookOpen as IconBookOpen,
        CalendarDays as IconCalendarDays,
        FolderOpen as IconFolderOpen,
        Layers3 as IconLayers3,
        MessageSquareText as IconMessageSquareText,
        Menu as IconMenu,
        Video as IconVideo,
        Presentation as IconPresentation,
        ShieldCheck as IconShieldCheck,
        Sparkles as IconSparkles,
        WandSparkles as IconWandSparkles,
        FileCheckCorner as IconFileCheckCorner,
        ClipboardCheck as IconClipboardCheck,
        X as IconX
    } from '@lucide/vue';
    import { onBeforeUnmount, onMounted, ref } from 'vue';

    import BrandLogo from '~/components/BrandLogo.vue';
    import BrandMark from '~/components/BrandMark.vue';
    import CapabilityShowcase from '~/components/CapabilityShowcase.vue';
    import FutureRoadmap from '~/components/FutureRoadmap.vue';
    import IntegrationTangle from '~/components/IntegrationTangle.vue';
    import LessonJourney from '~/components/LessonJourney.vue';
    import RoleWorkspace from '~/components/RoleWorkspace.vue';

    const { appUrl } = useRuntimeConfig().public;
    const registrationUrl = new URL('/auth/sign', appUrl).toString();
    const loginUrl = new URL('/auth/sign?mode=login', appUrl).toString();
    const legalUrl = new URL('/legal', appUrl).toString();
    const currentYear = new Date().getFullYear();
    const isScrolled = ref(false);
    const isMobileMenuOpen = ref(false);

    const updateHeader = () => isScrolled.value = window.scrollY > 18;
    const closeMobileMenu = () => isMobileMenuOpen.value = false;
    const closeMobileMenuOnEscape = (event : KeyboardEvent) => {
        if (event.key === 'Escape') closeMobileMenu();
    };

    onMounted(() => {
        updateHeader();
        window.addEventListener('scroll', updateHeader, { passive : true });
        window.addEventListener('keydown', closeMobileMenuOnEscape);
    });

    onBeforeUnmount(() => {
        window.removeEventListener('scroll', updateHeader);
        window.removeEventListener('keydown', closeMobileMenuOnEscape);
    });

    const principles = [
        { title : 'Понятно с первого дня', text : 'Знакомые сценарии и спокойный интерфейс без перегруженных панелей.', icon : IconWandSparkles },
        { title : 'Профиль ученика', text : 'В профиле ученика собраны занятия, задания и история оплат.', icon : IconLayers3 },
        { title : 'Расписание под рукой', text : 'В календаре можно посмотреть ближайшие уроки и выбрать время для нового занятия.', icon : IconPresentation },
        { title : 'Обратная связь', text : 'Проверяйте работы учеников и оставляйте комментарии к заданиям.', icon : IconCalendarDays },
        { title : 'Разные роли — общий процесс', text : 'Преподаватель управляет, а ученик видит ясный маршрут и следующий шаг.', icon : IconShieldCheck },
        { title : 'Можно начинать постепенно', text : 'Сначала расписание и ученики, затем остальные инструменты по необходимости.', icon : IconBookOpen }
    ];

    const startSteps = [
        { note : 'после регистрации', title : 'Создайте профиль', text : 'Добавьте предметы, условия занятий и доступное время.' },
        { note : 'без сложного импорта', title : 'Добавьте учеников', text : 'Соберите ближайшее расписание и основной учебный контекст.' },
        { note : 'в своём темпе', title : 'Подключайте инструменты', text : 'Выберите, с чего начать — с заданий, материалов или учёта оплат.' }
    ];
</script>
