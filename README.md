# EEG sleep staging

Classifies 30-second sleep epochs into Wake, N1, N2, N3 and REM. Individual project for the Biomedical Data Processing course (KU Leuven, 2026).

## Pipeline
1. FastICA fitted on the 15 training subjects only. The components most correlated with the EOG and EMG channels are removed automatically.
2. Zero-phase Butterworth band-pass, 0.5 to 30 Hz (`sosfiltfilt`), on Fpz-Cz.
3. Welch power spectral density, 60 bins of 0.5 Hz, in dB.
4. 40 scikit-learn pipelines compared with leave-one-subject-out cross-validation.
5. The selected model (RBF-SVM, balanced classes) is evaluated once on 5 held-out subjects.

## Result on the 5 held-out subjects (5,597 epochs)
| Accuracy | Macro-F1 | Cohen's kappa |
|---|---|---|
| 0.750 | 0.669 | 0.663 |

N1 is the weak point (F1 = 0.264): it is rare, and each epoch is classified without looking at its neighbours.

## Known limits
- The ICA is fitted once on all training subjects, so the cross-validation score (not the held-out score) may be slightly optimistic.
- Only one EEG channel and no temporal context.

## Credits
The imports, constants, data loading and `plot_subjects_features` come from the course skeleton and are marked in the notebook. AI assistants (Claude and ChatGPT) helped with debugging, documentation and wording. The data were provided by the course and are not included.
