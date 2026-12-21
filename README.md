# Seven-Stage Serverless Security Framework for CI/CD Pipelines — Research Artifacts

**Research article:** *A Seven-Stage Serverless Security Framework for CI/CD Pipelines: Multi-Level Evaluation and Cross-Orchestration Decision Reproducibility*  

## Scope and limitations
This release provides [pipeline-level decisions](Table_S1.csv), manuscript-reported aggregate experimental tables, the six supplied manuscript figures, and a **new independent metrics-recalculation utility**. The aggregate CSV rows were transcribed from the author's uploaded manuscript, not exported from original AWS execution logs. Consequently, this is an **aggregate-results verification package, not a complete reproduction archive**.

**Not included:** Original 32,120 artifact files; complete source-to-artifact inventory; 1,000 original pipeline manifest JSON files; detector Lambda source or pinned versions; actual Python/Boto3, Step Functions, or GitHub Actions workflow implementation. No placeholder has been represented as genuine original evidence.

## Repository contents
- [Table S1](Table_S1.csv): Cross-orchestration comparison results for the 1,000 pipeline scenarios.
- `docs/`: GitHub release checklist.
- `results/artifact_level/`: seven detector confusion matrices and overall counts from the manuscript.
- `results/pipeline_level/`: cross-orchestration aggregate results, attack multiplicity, execution counts.
- `figures/`: original manuscript PNG figures 1–6 (supplied in the author Overleaf ZIP).
- `datasets-metadata/`: stage sizes, labels, categories and artifact type descriptions; NOT raw datasets.
- `evaluation-scripts/`: independent, transparent script for metric recalculation and consistency checks; NOT the original experiment runner.
- `CITATION.cff`: software/archive citation metadata; adjust repository URL after publication.
- `SHA256_MANIFEST.csv`: hashes of all packaged files (other than itself).


## Reported headline findings
- 32,120 stage artifacts; 16,060 clean and 16,060 attacked; 46 attack categories.
- Artifact-level confusion matrix: TP 15,618; TN 15,479; FP 581; FN 442; accuracy 96.82%.
- 1,000 pipeline scenarios (500 clean; 500 attacked), each orchestration: TP 473, TN 496, FP 4, FN 27; accuracy 96.90%; recall 94.60%.
- Table S1 records identical decisions across all three orchestration mechanisms for all 1,000 pipelines.
