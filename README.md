# diamantidis-site

Ιστοσελίδα για ασφαλιστικό & επενδυτικό σύμβουλο (Ξάνθη · Κομοτηνή · Καβάλα · online).
Design στο Figma, υλοποίηση στο VS Code με το Claude Code.

## Στήσιμο (μία φορά)

Χρειάζεσαι Node.js 20 ή νεότερο (`node -v` για έλεγχο) και το Claude Code στο VS Code.

```bash
git clone https://github.com/eirinipechlivanidou03/diamantidis-site.git
cd diamantidis-site
npm install
```

Άνοιξε τον φάκελο στο VS Code και ξεκίνα το Claude Code. Την πρώτη φορά θα σε ρωτήσει
αν εμπιστεύεσαι το project και αν θέλεις να εγκαταστήσει το **Taste Skill**: πάτα ναι.

## Τι έχει μέσα

| Εργαλείο | Τι κάνει | Πού είναι |
|---|---|---|
| **Playwright CLI** | Ανοίγει το site σε browser, πατάει κουμπιά, συμπληρώνει τη φόρμα, τραβάει screenshots (κινητό & desktop). | `package.json` + `.claude/skills/playwright-cli` |
| **Taste Skill** | Κρατάει τον κώδικα μακριά από το «generic AI look». | Εγκαθίσταται από το Claude Code μέσω `.claude/settings.json` ([Leonxlnx/taste-skill](https://github.com/Leonxlnx/taste-skill)) |

Παράδειγμα για Playwright, μέσα στο Claude Code:
> Άνοιξε το site, κάνε τη διάγνωση μέχρι το τέλος, στείλε τη φόρμα και τράβα screenshots σε κινητό και desktop.
