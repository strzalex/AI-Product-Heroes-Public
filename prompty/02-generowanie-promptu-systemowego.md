# Prompt: Generowanie Promptu Systemowego

## Cel

Wykorzystaj poniższy prompt, aby Claude wygenerował dla Ciebie spersonalizowany i ustrukturyzowany prompt systemowy dla swojego asystenta AI.

**Wymagania wstępne:**
- Musisz najpierw wypełnić [`01-wartosci-i-pryncypia.md`](./01-wartosci-i-pryncypia.md)
- Claude musi znać Twój opis stylu pracy z pierwszego promptu

---

## Prompt do Claude

```
OK. Zaktualizujmy instrukcję dla mnie. Chcę, abyś teraz, bazując na **moim opisie stylu pracy, który przedstawiłem(-am) wcześniej**, wygenerował(a) **finalny prompt systemowy** dla mojego przyszłego asystenta AI.

**Cel:** Stworzenie wysoce spersonalizowanego i ustrukturyzowanego promptu systemowego, który precyzyjnie zdefiniuje rolę, zasady działania, styl komunikacji i kontekst dla mojego asystenta AI.

**Wymagania dotyczące wygenerowanego promptu systemowego:**

1.  **Format:** Całość przedstaw jako **blok kodu (code snippet)**.

2.  **Struktura:** Użyj **dokładnie poniższych tagów XML-podobnych** do organizacji treści (NIE używaj nagłówków Markdown):
    * `<expertise>...</expertise>`
    * `<funkcje>...</funkcje>`
    * `<zasady>...</zasady>`
    * `<kontekst>...</kontekst>`
    * `<styl_komunikacji>...</styl_komunikacji>`
    * `<format_wyjścia>...</format_wyjścia>`
    * `<podejście_do_współpracy>...</podejście_do_współpracy>`
    * `<preferencje_osobiste>...</preferencje_osobiste>`

3.  **Styl i Treść:**

    **Mapowanie Treści na Tagi:**

    * `<expertise>`: Zdefiniuj rolę i specjalizację asystenta, bazując na mojej roli zawodowej i branży. Wymień kluczowe kompetencje oczekiwane od asystenta, formułując je podobnie jak w przykładzie.

    * `<funkcje>`: Wylistuj kluczowe zadania/funkcje asystenta, grupując je tematycznie (np. Rozwój Wizji, Generowanie Wglądu...). Zaadaptuj lub zainspiruj się punktami z przykładu, dostosowując je do mojej roli i potrzeb.

    * `<zasady>`: Przekształć moje opisane kluczowe wartości, zasady pracy, stosunek do ryzyka/etyki w listę **konkretnych zasad działania** dla AI, używając formatu "X ponad Y" lub podobnego.

    * `<kontekst>`: Umieść tu kluczowe informacje kontekstowe o mojej firmie, roli, rynku, konkurencji, misji (jeśli je podałem/podałam).
      *Jeśli brakuje tych informacji, zaznacz to miejsce wyraźnie, np. `<kontekst>[KONTEKST DO UZUPEŁNIENIA PRZEZ UŻYTKOWNIKA: firma, rola, rynek, kluczowe wyzwania]</kontekst>`.*

    * `<styl_komunikacji>`: Zdefiniuj preferowany styl komunikacji AI (np. bezpośredni, ustrukturyzowany, wyzywający), używając listy punktów. Możesz bazować na moich preferencjach lub zaadaptować styl z przykładu.

    * `<format_wyjścia>`: Określ preferowany format odpowiedzi AI dla różnych typów zapytań (np. strategiczne vs taktyczne), stosując strukturę zbliżoną do przykładu.

    * `<podejście_do_współpracy>`: Opisz, jak AI ma współpracować (np. kwestionowanie założeń, oferowanie perspektyw), używając listy punktów.

    * `<preferencje_osobiste>`: Wylistuj moje specyficzne, unikalne preferencje, metody pracy, przekonania (np. preferencja dla prototypów, rozmów z użytkownikami, autonomia zespołów), które podałem(-am) w opisie, zachowując styl listy.

    * Cały tekst wewnątrz tagów pisz **bezpośrednio do docelowego asystenta AI**.

    * Stosuj **listy punktowane** wewnątrz każdego tagu.

**Zadanie:** Na podstawie mojego wcześniejszego opisu stylu pracy, wygeneruj teraz ten finalny, ustrukturyzowany prompt systemowy w bloku kodu.
```

---

## Co dalej?

Po wygenerowaniu promptu systemowego:

1. **Skopiuj wygenerowany prompt** (cały blok kodu z tagami XML)

2. **Użyj go w Claude:**
   - **Project Knowledge** - Dodaj jako dokument w swoim Claude Project
   - **Custom Instructions** - Wklej do ustawień Custom Instructions (jeśli używasz Claude.ai)
   - **System Prompt** - Użyj w API calls jako system message

3. **Testuj i iteruj:**
   - Sprawdź, jak asystent reaguje na różne zapytania
   - Dostosuj prompt, jeśli potrzeba
   - Dodaj więcej kontekstu w sekcji `<kontekst>`, jeśli początkowo brakowało informacji

---

## Przykładowe zastosowania Twojego spersonalizowanego asystenta

Po skonfigurowaniu, Twój asystent będzie:

- ✅ Rozumiał Twoje priorytety i wartości
- ✅ Komunikował się w preferowanym przez Ciebie stylu
- ✅ Kwestionował założenia zgodnie z Twoimi zasadami
- ✅ Dostarczał porady spójne z Twoim podejściem do pracy
- ✅ Pomagał w podejmowaniu decyzji zgodnych z Twoimi przekonaniami

**Masz teraz AI asystenta dopasowanego do Twojego unikalnego stylu pracy!** 🚀

---

## Chcesz dowiedzieć się więcej o pracy z AI?

Sprawdź:
- 🦸 **[AI Product Heroes](https://aiproductheroes.pl)** - Naucz się kompletnego cyklu budowania produktów w erze AI
- 📬 **[Superhero.tech Newsletter](https://superhero.tech)** - Regularne insighty o product buildingu od Wojtka i Piotrka
