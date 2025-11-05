# BKK Adatforrások

A **BKK FUTÁR rendszerének** tervezett és valós idejű adatai három formában érhetők el.  
A valós idejű adatok használatához **érvényes API kulcs** szükséges, amely a **Kulcskezelés** menüpontban igényelhető.

---

## Telepítés és futtatás

1. Klónozd a repót, majd lépj be a `web` mappába: `cd web`
2. Telepítsd a függőségeket: `npm install`
3. Hozz létre egy `.env` fájlt, és add meg benne a kulcsodat, például `VITE_BKK_API_KEY=SAJAT_KULCS`
4. Indítsd a fejlesztői szervert: `npm run dev`
5. Produkciós buildhez futtasd: `npm run build`

---

## Elérhető adatforrások

1. **FUTÁR API** – alkalmazásokból közvetlenül használható  
2. **GTFS fájl** – a tervezett menetrendi adatbázis  
3. **GTFS-realtime végpontok** – a GTFS-hez képest történt valós idejű változásokat tartalmazza  

---

## FUTÁR API

A FUTÁR API alkalmazásokban könnyen felhasználható.  
Leírása: **OpenAPI formátumban** elérhető a `futar-openapi.yaml` fájlban.

- **API kulcs szükséges**, amelyet `key` query paraméterként kell megadni.  
- A **Swagger Editor** segítségével kipróbálható az API, a kulcs megadása után.  

---

## GTFS (General Transit Feed Specification)

A **tervezett menetrend** GTFS formátumban érhető el, és néhány naponta frissül.

🔗 [Terv GTFS adatcsomag (budapest_gtfs.zip)](https://opendata.bkk.hu/data/sources/budapest_gtfs.zip)

### A ZIP tartalma

| Fájlnév | Leírás / Példa tartalom |
|----------|-------------------------|
| **agency.txt** | `agency_id,agency_name,agency_url,agency_timezone,agency_lang,agency_phone` |
| **calendar_dates.txt** | `D05803RA2VVKYM-021,20251123,1` |
| **feed_info.txt** | `feed_id,feed_publisher_name,feed_publisher_url,feed_lang,feed_start_date,feed_end_date,feed_version`<br>`BKK,BKK Zrt.,https://www.bkk.hu,hu,20251103,20251205,2234.20251105` |
| **pathways.txt** | `pathway_id,pathway_mode,is_bidirectional,from_stop_id,to_stop_id,traversal_time`<br>`LM4KF1-LM4KFA,1,1,LM4KF1,LM4KFA,90` |
| **routes.txt** | `agency_id,route_id,route_short_name,route_long_name,route_type,route_desc,route_color,route_text_color,route_sort_order`<br>`BKK,0050,5,,3,"Pasaréti tér / Rákospalota, Kossuth utca",009EE3,FFFFFF,20` |
| **shapes.txt** | `shape_id,shape_pt_sequence,shape_pt_lat,shape_pt_lon,shape_dist_traveled`<br>`0976,11470,47.474042,19.046862,0.0` |
| **stop_times.txt** | `trip_id,stop_id,arrival_time,departure_time,stop_sequence,stop_headsign,pickup_type,drop_off_type,shape_dist_traveled`<br>`C0418310,F04181,08:03:00,08:03:00,0,,,,0.0` |
| **stops.txt** | `stop_id,stop_name,stop_lat,stop_lon,stop_code,location_type,location_sub_type,parent_station,wheelchair_boarding`<br>`002133,"Örs vezér tere M+H, déli tárolótér",47.500366,19.135700,002133,,,,` |
| **trips.txt** | `route_id,trip_id,service_id,trip_headsign,direction_id,block_id,shape_id,wheelchair_accessible,bikes_allowed`<br>`8140,C0418310,C04183AHPMAA-011,"Soroksár, Molnár-sziget",0,C04183_8140_1_5,Y701,1,1` |

---

## GTFS-realtime

A menetrendhez viszonyítva történt változások és az aktuális járművek adatai a  
**GTFS-realtime** szabvány szerint érhetők el, kiegészítve a hivatalos **GTFS-realtime Extensions** leírással.

Ezek **bináris Protocol Buffers** fájlok, melyekhez a leírók itt találhatók:

- [`gtfs-realtime.proto`](https://developers.google.com/transit/gtfs-realtime/)  
- [`gtfs-realtime-realcity.proto`](https://opendata.bkk.hu/docs/gtfs-realtime-realcity.proto)  

A végpontok használatához **API kulcsot** kell megadni a `key` paraméterben.

---

## GTFS-realtime végpontok

### 🚍 Jármű pozíciók
- **Fejlesztéshez (bináris):**  
  `https://go.bkk.hu/api/query/v1/ws/gtfs-rt/full/VehiclePositions.pb?key=IGÉNYELT_KULCS`
- **Hibakereséshez (szöveges):**  
  `https://go.bkk.hu/api/query/v1/ws/gtfs-rt/full/VehiclePositions.txt?key=IGÉNYELT_KULCS`

### 🕒 Menet módosítások
- **Fejlesztéshez:**  
  `https://go.bkk.hu/api/query/v1/ws/gtfs-rt/full/TripUpdates.pb?key=IGÉNYELT_KULCS`
- **Hibakereséshez:**  
  `https://go.bkk.hu/api/query/v1/ws/gtfs-rt/full/TripUpdates.txt?key=IGÉNYELT_KULCS`

### ⚠️ Zavarok
- **Fejlesztéshez:**  
  `https://go.bkk.hu/api/query/v1/ws/gtfs-rt/full/Alerts.pb?key=IGÉNYELT_KULCS`
- **Hibakereséshez:**  
  `https://go.bkk.hu/api/query/v1/ws/gtfs-rt/full/Alerts.txt?key=IGÉNYELT_KULCS`

---

## Frissítési gyakoriság

Az adatok **10 másodpercenként** frissülnek,  
ezért **5 másodpercnél sűrűbb lekérések nem javasoltak.**

---

## Felhasználási feltételek

Az adatokat a BKK szerverei szolgálják ki.  
A BKK fenntartja a jogot, hogy a **túlzott terhelést** okozó kulcsokat korlátozza.

Üzleti vagy speciális adat-integrációs igény esetén:  
📧 **bkk@bkk.hu**

---

## Licenc

A BKK által közzétett adatok a **Creative Commons 4.0 Nemzetközi (CC BY 4.0)** licenc alatt érhetők el.

### Felhasználási jogok
Bárki:
- felhasználhatja,
- megoszthatja,
- feldolgozhatja,
- alkalmazásokban, kutatásokban vagy más projektekben hasznosíthatja,

feltéve, hogy a forrást az alábbi módon megjelöli:

> **Adatok forrása: BKK Zrt., CC BY 4.0**

🔗 [A teljes licencszöveg megtekintése](https://creativecommons.org/licenses/by/4.0/deed.hu)