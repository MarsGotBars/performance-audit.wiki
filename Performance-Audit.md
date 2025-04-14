# Performance audit www.softwarevrienden.nl
[//]: # (Dit is een project waar ik voor freelance!)

## Lighthouse test

### Mobile
#### Score 43
<img width="1100" alt="Screenshot 2025-04-14 at 13 22 01" src="https://github.com/user-attachments/assets/a185e3dc-7bd1-42ff-9f7c-28aad3436969" />

#### Metrics
<img width="503" alt="Screenshot 2025-04-14 at 13 23 25" src="https://github.com/user-attachments/assets/9e314667-6296-46b5-a541-1428c39c1649" />

#### Diagnostics
<img width="517" alt="Screenshot 2025-04-14 at 13 25 16" src="https://github.com/user-attachments/assets/2f439c17-309b-46da-b8b7-d1c74b3c543e" />

##### Passed audits
<img width="499" alt="Screenshot 2025-04-14 at 13 47 24" src="https://github.com/user-attachments/assets/27d1ea72-351e-4233-bc34-1002be1997a3" />

1. Defer offscreen images

> Images zijn lazy loaded

2. Minified CSS

> CSS is zo kort mogelijk gemaakt!

3. Efficiently encode images

> Compress plaatjes

4. Initial server response time was short 

> Pagina's worden snel ge-served aan users

5. Avoid multiple page redirects

> website bevat geen (drie+)dubbele redirects

6. Use HTTP/2

> Beter dan HTTP/1!

7. Use video formats for animated content

> Geen gebruik van gifs, ipv hiervan zijn er (webm) videos en lottie files!

8. Remove duplicate modules in JavaScript bundles

> JS bevat geen dubbele imports van dezelfde scripts

9. Preload Largest Contentful Paint image

> LCP image wordt ge-preload (weet niet zeker of dit klopt aangezien er bij punt 6 bij [Problemen](#Problemen) wordt aangegeven dat de LCP image lazy loaded is...

10. Avoids enormous network payloads 

> De website is niet gigantisch in bytes (maar 2.6mb...)

11. Uses passive listeners to improve scrolling performance 

> event listeners staan als passive gemarkeerd

12. Avoids document.write()

> Inefficiënte manier om third-party scripts in te laden

13. Has a <meta name="viewport"> tag with width or initial-scale

> Optimizes mobile display 

14. Page didn't prevent back/forward cache restoration

> Vele pagina's linken goed door / terug op elkaar

##### Problemen
1. Zeer lange LCP van wel 16.830ms (16.83s)

> Het belangrijkste element had 16.83s nodig om in te laden

2. Reduce JS load time (4.6 s)

> De main JS inladen duurde 4.6s

3. Reduce the impact of third-party code

> Externe scripts zorgen ervoor dat de pagina langer laad

4. Eliminate render blocking resources

> Er zijn resources die ervoor zorgen dat de pagina niks rendert tot ze geladen zijn (third-party hoogst waarschijnlijk)

5. Reduce unused CSS

> Pagina bevat veel ongebruikte CSS regels, deze worden allemaal gelezen en niet gebruikt dus haal ze weg.

6. LCP image was lazily loaded

> Er staat loading="lazy" op het main plaatje (niet heel handig)

7. Reduce unused JS

> Zelfde als punt 5

8. Enable text compression

> Resources zoals CSS & JS zijn niet gezipt (zou 79kb besparen)

9. Serve images in next-gen formats

> Veel plaatjes staan als png of jpeg ipv webp / avif

10. Properly size images

> Geef images een size (height & width) per image, ipv ze zonder sizing te weergeven.

##### Warnings
11. Image elements do not have explicit width and height

> Zelfde als punt 10

12. Minify JS

> haalt spaces weg en zet het om in (hard-to-read) korte code die kb's bespaart

13. Serve static assets with an efficient cache-policy

> Deze resources hebben geen TTL (time to live) waardoor ze altijd opnieuw opgehaald moeten worden als de gebruiker de (home in dit geval) pagina bezoekt.

14. Ensure text remains visible during webfont load

> [Sommige fonts veroorzaken witte flashes](https://developer.chrome.com/docs/lighthouse/performance/font-display/?utm_source=lighthouse&utm_medium=devtools#:~:text=Some%20browsers%20hide%20text%20until%20the%20font%20loads%2C%20causing%20a%20flash%20of%20invisible%20text%20(FOIT).)

15. Avoid serving legacy JavaScript to modern browsers

> IPV polyfills (legacy code) is het beter om feature detection te gebruiken voor Progressive Enhancement

16. Avoid an excessive DOM size 
Veel elementen zorgt voor veel memory gebruik, iets wat mobiele apparaten weinig van hebben

### Desktop

#### Score 75
<img width="1458" alt="Screenshot 2025-04-14 at 14 02 16" src="https://github.com/user-attachments/assets/398ab6ed-3e87-4e77-b44f-5424d0434545" />

#### Verschillen [Mobile](#Mobile) & [Desktop](#Desktop)
Desktop krijgt een veel hogere score; Het lijkt erop dat de plaatjes voor desktop veel beter ge-optimised zijn
Ook is er geen unused js & wordt er geen error meer weergeven voor de third-party blocking (js) code.
