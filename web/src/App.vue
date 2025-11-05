<template>
  <div class="app-shell">
    <section class="app-card">
      <header class="heading">
        <h1>Budapesti FUTÁR élő érkezések</h1>
        <p>
          Írd be a keresett megálló nevét, válassz a javaslatok közül, és kövesd az
          érkező járatokat 10 másodpercenként frissítve.
        </p>
      </header>

      <div class="settings-grid">
        <div class="field">
          <label for="api-key">FUTÁR API kulcs</label>
          <div class="api-key-wrapper">
            <input
              id="api-key"
              v-model="apiKey"
              :type="apiKeyVisible ? 'text' : 'password'"
              class="text-input"
              placeholder="Add meg az API kulcsodat"
              autocomplete="off"
              spellcheck="false"
            />
            <button type="button" class="toggle-visibility" @click="toggleApiKeyVisibility">
              {{ apiKeyVisible ? 'Elrejtés' : 'Mutat' }}
            </button>
          </div>
          <p class="note">
            A kulcsot csak a böngésződ helyi tárhelyén tároljuk. Új kulcsot a BKK
            Kulcskezelés felületén igényelhetsz.
          </p>
        </div>

        <div class="field">
          <label for="stop-search">Megálló keresése</label>
          <div class="search-box">
            <input
              id="stop-search"
              v-model="searchQuery"
              :class="['text-input', searchError ? 'error' : '']"
              type="text"
              placeholder="Pl. Astoria, Széll Kálmán tér"
              autocomplete="off"
              spellcheck="false"
              @focus="handleSearchFocus(true)"
              @blur="handleSearchBlur"
            />
            <div v-if="showSuggestionPanel" class="suggestion-panel">
              <template v-if="isSearching">
                <div class="suggestion-item">
                  <span class="note">Keresés…</span>
                </div>
              </template>
              <template v-else-if="suggestions.length">
                <button
                  v-for="stop in suggestions"
                  :key="stop.id"
                  type="button"
                  class="suggestion-item"
                  @mousedown.prevent="selectStop(stop)"
                >
                  <div class="suggestion-main">
                    <span class="stop-name">{{ stop.name }}</span>
                    <span v-if="stop.code" class="stop-code">#{{ stop.code }}</span>
                  </div>
                  <p v-if="stop.description" class="note">{{ stop.description }}</p>
                  <div v-if="stop.routes.length" class="route-badges">
                    <span
                      v-for="route in stop.routes"
                      :key="route.id"
                      class="route-badge"
                      :style="{
                        background: route.color,
                        color: route.textColor || '#fff'
                      }"
                    >
                      {{ route.label }}
                    </span>
                  </div>
                </button>
              </template>
              <template v-else>
                <div class="suggestion-item">
                  <span class="note">Nincs találat. Próbálj másik kifejezést.</span>
                </div>
              </template>
            </div>
          </div>
          <p v-if="searchError" class="note" style="color: #dc2626">{{ searchError }}</p>
        </div>
      </div>

      <div v-if="selectedStop" class="status-banner">
        <div>
          <strong>{{ selectedStop.name }}</strong>
          <span v-if="selectedStop.code"> · #{{ selectedStop.code }}</span>
          <div v-if="limitExceeded" class="note" style="margin-top: 0.25rem; color: #ef4444">
            A lista csonkítva lehet (limitált találat).
          </div>
        </div>
        <div class="status-actions">
          <button
            type="button"
            class="primary-button"
            @click="manualRefresh"
            :disabled="!canQuery || arrivalsLoading || isRefreshing"
          >
            Frissítés
          </button>
          <span class="refresh-note">
            <template v-if="lastUpdatedText">
              Utolsó frissítés: {{ lastUpdatedText }}
              <span v-if="isRefreshing" class="spinner" style="width: 18px; height: 18px; margin-left: 0.5rem"></span>
            </template>
            <template v-else>Válassz megállót a kezdéshez</template>
          </span>
        </div>
      </div>

      <section>
        <h2 class="section-title">Érkező járatok</h2>
        <div v-if="arrivalsLoading" class="loader-row">
          <div class="spinner"></div>
        </div>
        <div v-else-if="arrivalsError" class="error-state">{{ arrivalsError }}</div>
        <div v-else-if="arrivals.length" class="departure-list">
          <article
            v-for="departure in arrivals"
            :key="departure.id"
            class="departure-card"
            :style="{
              '--chip-bg': departure.chipBg,
              '--chip-text': departure.chipText
            }"
          >
            <div class="route-chip">{{ departure.routeLabel }}</div>
            <div class="departure-body">
              <span class="departure-headsign">{{ departure.headsign }}</span>
              <span class="departure-meta">
                {{ departure.secondaryLine }}
                <template v-if="departure.platform">
                  · Peron: {{ departure.platform }}
                </template>
              </span>
              <span v-if="departure.scheduledText" class="departure-meta">
                {{ departure.scheduledText }}
              </span>
            </div>
            <div class="time-block">
              <span class="time-primary">{{ departure.primaryTime }}</span>
              <span class="time-secondary">{{ departure.relativeText }}</span>
              <span
                class="delay-tag"
                :class="departure.delayClass"
              >
                {{ departure.delayLabel }}
              </span>
            </div>
          </article>
        </div>
        <div v-else class="empty-state">
          <template v-if="selectedStop">
            Jelenleg nincs további érkező járat a megadott időablakban.
          </template>
          <template v-else>
            Először válassz megállót a listából.
          </template>
        </div>
      </section>
    </section>
  </div>
</template>

<script setup lang="ts">
import { computed, onMounted, onUnmounted, ref, watch } from "vue";

const API_BASE_URL = "https://futar.bkk.hu/api/query/v1/ws/otp/api/where";
const STORAGE_KEY = "bkk-futar-api-key";

interface RouteBadge {
  id: string;
  label: string;
  color?: string;
  textColor?: string;
}

interface StopSuggestion {
  id: string;
  name: string;
  code?: string;
  description?: string;
  routes: RouteBadge[];
}

interface DepartureRow {
  id: string;
  routeLabel: string;
  headsign: string;
  platform?: string;
  scheduledText?: string;
  primaryTime: string;
  secondaryLine: string;
  relativeText: string;
  delayLabel: string;
  delayClass: "delay-late" | "delay-early" | "delay-on-time";
  chipBg: string;
  chipText: string;
  effectiveMs: number;
}

const apiKey = ref("");
const apiKeyVisible = ref(false);
const searchQuery = ref("");
const searchError = ref("");
const suggestions = ref<StopSuggestion[]>([]);
const isSearching = ref(false);
const searchFocused = ref(false);
const selectedStop = ref<StopSuggestion | null>(null);
const arrivals = ref<DepartureRow[]>([]);
const arrivalsLoading = ref(false);
const arrivalsError = ref("");
const arrivalsUpdatedAt = ref<number | null>(null);
const limitExceeded = ref(false);
const isRefreshing = ref(false);
let refreshTimer: number | null = null;
let arrivalsController: AbortController | null = null;
let hasBootstrappedKey = false;

onMounted(() => {
  try {
    const stored = localStorage.getItem(STORAGE_KEY);
    if (stored) {
      apiKey.value = stored;
    }
  } catch (error) {
    console.warn("Nem sikerült beolvasni az API kulcsot a localStorage-ból.", error);
  } finally {
    hasBootstrappedKey = true;
  }
});

onUnmounted(() => {
  clearAutoRefresh();
  if (arrivalsController) {
    arrivalsController.abort();
    arrivalsController = null;
  }
});

watch(
  apiKey,
  (value) => {
    try {
      localStorage.setItem(STORAGE_KEY, value);
    } catch (error) {
      console.warn("Nem sikerült elmenteni az API kulcsot a localStorage-ba.", error);
    }
    if (hasBootstrappedKey && selectedStop.value && value.trim()) {
      void fetchArrivals(true);
      setupAutoRefresh();
    }
  },
  { flush: "post" }
);

const canQuery = computed(() => Boolean(apiKey.value.trim()));

const showSuggestionPanel = computed(
  () => searchFocused.value && (isSearching.value || suggestions.value.length > 0 || searchQuery.value.trim().length >= 2)
);

const lastUpdatedText = computed(() => {
  if (!arrivalsUpdatedAt.value) {
    return "";
  }
  return new Date(arrivalsUpdatedAt.value).toLocaleTimeString("hu-HU", {
    hour: "2-digit",
    minute: "2-digit",
    second: "2-digit"
  });
});

watch(
  searchQuery,
  (term) => {
    searchError.value = "";
    if (!term.trim()) {
      suggestions.value = [];
      return;
    }
    if (term.trim().length < 2) {
      suggestions.value = [];
      return;
    }
    if (!canQuery.value) {
      searchError.value = "Előbb add meg az API kulcsot.";
      suggestions.value = [];
      return;
    }
    debouncedSearch(term.trim());
  },
  { flush: "post" }
);

const debouncedSearch = debounce(async (term: string) => {
  if (!canQuery.value) {
    return;
  }
  isSearching.value = true;
  try {
    const params = new URLSearchParams();
    params.set("key", apiKey.value.trim());
    params.set("query", term);
    params.set("version", "4");
    params.append("includeReferences", "true");

    const response = await fetch(`${API_BASE_URL}/search?${params.toString()}`);

    if (!response.ok) {
      throw new Error(`Keresés sikertelen (${response.status})`);
    }

    const payload = await response.json();
    const entry = payload?.data?.entry;
    const references = payload?.data?.references ?? {};
    const stopIds: string[] = Array.isArray(entry?.stopIds) ? entry.stopIds : [];
    const uniqueIds = Array.from(new Set(stopIds));

    const stopsRef = references?.stops ?? {};
    const routesRef = references?.routes ?? {};

    suggestions.value = uniqueIds
      .map((id: string) => stopsRef[id])
      .filter(Boolean)
      .map((stop: any) => {
        const routes: RouteBadge[] = (Array.isArray(stop.routeIds) ? stop.routeIds : [])
          .slice(0, 8)
          .map((routeId: string) => {
            const routeInfo = routesRef[routeId];
            const label = routeInfo?.shortName || routeInfo?.style?.icon?.text || "?";
            return {
              id: routeId,
              label,
              color: normaliseColor(routeInfo?.style?.color, "#1d4ed8"),
              textColor: normaliseColor(routeInfo?.style?.icon?.textColor, "#ffffff")
            };
          });
        return {
          id: stop.id,
          name: stop.name,
          code: stop.code,
          description: stop.description,
          routes
        } satisfies StopSuggestion;
      });
  } catch (error: unknown) {
    console.error("Keresési hiba", error);
    searchError.value = error instanceof Error ? error.message : "Ismeretlen hiba történt a keresés közben.";
    suggestions.value = [];
  } finally {
    isSearching.value = false;
  }
}, 350);

function handleSearchFocus(value: boolean) {
  searchFocused.value = value;
}

function handleSearchBlur() {
  window.setTimeout(() => {
    searchFocused.value = false;
  }, 120);
}

const selectStop = async (stop: StopSuggestion) => {
  selectedStop.value = stop;
  searchQuery.value = stop.name;
  searchFocused.value = false;
  suggestions.value = [];
  arrivalsError.value = "";
  arrivals.value = [];
  limitExceeded.value = false;
  clearAutoRefresh();
  await fetchArrivals(true);
  setupAutoRefresh();
};

async function manualRefresh() {
  if (!selectedStop.value || !canQuery.value) {
    return;
  }
  await fetchArrivals(false);
}

function setupAutoRefresh() {
  clearAutoRefresh();
  refreshTimer = window.setInterval(() => {
    void fetchArrivals();
  }, 10_000);
}

function clearAutoRefresh() {
  if (refreshTimer !== null) {
    clearInterval(refreshTimer);
    refreshTimer = null;
  }
}

async function fetchArrivals(initial = false) {
  if (!selectedStop.value || !canQuery.value) {
    return;
  }

  if (arrivalsController) {
    arrivalsController.abort();
  }

  const controller = new AbortController();
  arrivalsController = controller;

  if (initial || arrivals.value.length === 0) {
    arrivalsLoading.value = true;
  } else {
    isRefreshing.value = true;
  }

  try {
    const params = new URLSearchParams();
    params.set("key", apiKey.value.trim());
    params.append("stopId", selectedStop.value.id);
    params.set("minutesBefore", "0");
    params.set("minutesAfter", "45");
    params.set("limit", "60");
    params.append("includeReferences", "true");
    params.set("version", "4");

    const response = await fetch(`${API_BASE_URL}/arrivals-and-departures-for-stop?${params.toString()}`, {
      signal: controller.signal
    });

    if (!response.ok) {
      throw new Error(`Nem sikerült lekérni az érkező járatokat (${response.status}).`);
    }

    const payload = await response.json();
    const data = payload?.data;
    const entry = data?.entry;
    const references = data?.references ?? {};
    const stopTimes: any[] = Array.isArray(entry?.stopTimes) ? entry.stopTimes : [];
    const currentTimeMs: number = typeof payload?.currentTime === "number" ? payload.currentTime : Date.now();

    const tripsRef = references?.trips ?? {};
    const routesRef = references?.routes ?? {};

    const rows: DepartureRow[] = [];

    for (const stopTime of stopTimes) {
      const scheduledDepartureMs = toMillis(stopTime.departureTime) ?? toMillis(stopTime.arrivalTime);
      const predictedDepartureMs = toMillis(stopTime.predictedDepartureTime) ?? toMillis(stopTime.predictedArrivalTime);
      const effectiveMs = predictedDepartureMs ?? scheduledDepartureMs;

      if (!effectiveMs) {
        continue;
      }

      if (effectiveMs + 60_000 < currentTimeMs) {
        continue;
      }

      const trip = stopTime.tripId ? tripsRef[stopTime.tripId] : undefined;
      const route = trip?.routeId ? routesRef[trip.routeId] : undefined;

      const routeLabel = route?.shortName || route?.style?.icon?.text || "?";
      const headsign = stopTime.stopHeadsign || trip?.tripHeadsign || "";
      const platform = stopTime.platformCode || undefined;

      const hasRealtime = Boolean(predictedDepartureMs) && !stopTime.predictionScheduled;

      const scheduledText = predictedDepartureMs && scheduledDepartureMs && Math.abs(predictedDepartureMs - scheduledDepartureMs) > 60_000
        ? `Menetrend: ${formatTime(scheduledDepartureMs)}`
        : undefined;

      const relativeText = formatRelative(effectiveMs, currentTimeMs);
      const delayInfo = resolveDelayLabel(scheduledDepartureMs, predictedDepartureMs);

      rows.push({
        id: `${stopTime.tripId ?? "trip"}-${effectiveMs}`,
        routeLabel,
        headsign,
        platform,
        scheduledText,
        primaryTime: formatTime(effectiveMs),
        secondaryLine: hasRealtime ? "Valós idejű adat" : "Menetrend szerinti adat",
        relativeText,
        delayLabel: delayInfo.label,
        delayClass: delayInfo.cssClass,
        chipBg: normaliseColor(route?.style?.color, "#2563eb"),
        chipText: normaliseColor(route?.style?.icon?.textColor, "#ffffff"),
        effectiveMs
      });
    }

    rows.sort((a, b) => a.effectiveMs - b.effectiveMs);

    arrivals.value = rows;
    arrivalsUpdatedAt.value = currentTimeMs;
    limitExceeded.value = Boolean(data?.limitExceeded);
  arrivalsError.value = "";
  } catch (error: unknown) {
    if ((error as Error).name === "AbortError") {
      return;
    }
    console.error("Lekérési hiba", error);
    arrivalsError.value = error instanceof Error ? error.message : "Ismeretlen hiba történt az adatok lekérése közben.";
  } finally {
    arrivalsController = null;
    arrivalsLoading.value = false;
    isRefreshing.value = false;
  }
}

function debounce<T extends (...args: any[]) => void>(fn: T, delay: number) {
  let timer: number | undefined;
  return (...args: Parameters<T>) => {
    if (timer) {
      clearTimeout(timer);
    }
    timer = window.setTimeout(() => {
      fn(...args);
    }, delay);
  };
}

function toMillis(value: unknown) {
  return typeof value === "number" ? value * 1000 : undefined;
}

function formatTime(ms: number) {
  return new Date(ms).toLocaleTimeString("hu-HU", {
    hour: "2-digit",
    minute: "2-digit"
  });
}

function formatRelative(targetMs: number, referenceMs: number) {
  const diffMinutes = Math.round((targetMs - referenceMs) / 60000);
  if (diffMinutes <= 0) {
    return "Azonnal";
  }
  if (diffMinutes === 1) {
    return "1 perc múlva";
  }
  return `${diffMinutes} perc múlva`;
}

function resolveDelayLabel(scheduledMs?: number, predictedMs?: number) {
  if (!scheduledMs || !predictedMs) {
    return {
      label: "Menetrend szerint",
      cssClass: "delay-on-time" as const
    };
  }
  const diff = predictedMs - scheduledMs;
  const diffMinutes = Math.round(diff / 60000);
  if (diff > 60_000) {
    return {
      label: `Késik ${diffMinutes} percet`,
      cssClass: "delay-late" as const
    };
  }
  if (diff < -60_000) {
    return {
      label: `Korábban indul ${Math.abs(diffMinutes)} perccel`,
      cssClass: "delay-early" as const
    };
  }
  return {
    label: "Pontosan",
    cssClass: "delay-on-time" as const
  };
}

function normaliseColor(value: unknown, fallback: string) {
  if (!value || typeof value !== "string") {
    return fallback;
  }
  const trimmed = value.trim();
  if (!trimmed) {
    return fallback;
  }
  return trimmed.startsWith("#") ? trimmed : `#${trimmed}`;
}

function toggleApiKeyVisibility() {
  apiKeyVisible.value = !apiKeyVisible.value;
}
</script>
