# Isle of Man law: court judgments

Part of [lexifina/global-law](https://github.com/lexifina/global-law), one git history for every country's law: this is the Isle of Man's case law, which global-law reads at `isle-of-man/national/caselaw/`.

Judgments of the Isle of Man courts as the Isle of Man Courts of Justice publish them on Judgments Online (judgments.im): the Staff of Government Division (the Island's Court of Appeal), the High Court (Civil and Chancery procedure, and the older Chancery and Common Law Divisions), the Court of General Gaol Delivery, the Summary Courts, the Coroner of Inquests, the Licensing Courts, the Land Commissioner, the Employment and Equality Tribunal and the Social Security Commissioner; and appeals from the Island decided by the Judicial Committee of the Privy Council (from Judgments Online and jcpc.uk). One file and one commit per judgment, in the order the judgments were given, dated the judgment day. Text comes from the judgment page or the text layer of the judgment PDF; for PDFs that are scans without a text layer it is text by OCR (Tesseract), stated in the commit's `Text-source`, and kept only when it passes a quality check.

Protected cases are left out: children and family (including the High Court's Family Business and Family Division), health (including disability and incapacity benefit appeals), sexual offences and asylum, and anything under a reporting restriction. Anonymisation by the court on its own is not a reason to leave a judgment out.

Layout: `<court>/<year>/<judgment-id>.md` (`staff-of-government-division/2024/j3300.md` is Judgments Online document J3300); Privy Council appeals that only jcpc.uk publishes sit at `privy-council/<year>/ukpc-<n>.md`. Each file has YAML front matter (court, date, number, url, source).

Currently: 2,781 judgments, 1987-03-03 to 2026-12-07 (86.7% of the 3,206 judgments Judgments Online lists); 385 held back as protected.

Not here: judgments before 2000, which the courts hold on paper only (General Registry Library).
