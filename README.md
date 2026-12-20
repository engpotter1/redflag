# REDFLAG — a job-scam detector you can watch train

REDFLAG reads a job posting and decides whether it is a scam, and shows you why. It learns the habits that give scams away, asking for payment for training or registration, pushing the conversation onto Telegram, refusing to name the company, promising large weekly earnings for no experience, from a labelled corpus, and it trains in your browser rather than calling an API. Nothing is hidden behind a model you cannot see: the page plots the loss as it trains, shows the confusion matrix on postings it never trained on, and lists the words that pushed each verdict. It also has a panel where you paste a real posting and get the verdict with its evidence.

Built for ForgeHacks in December 2026, inside their submission window on 20 December.

Live: https://engpotter1.github.io/redflag/

`redflag.html` is the whole application, a single self-contained file.
