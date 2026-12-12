# StatAgent

**Would you trust an automated recommendation about which distribution to use?** Start with count data whose origin you already know. That gives you a way to challenge the recommendation.

<picture>
  <source media="(max-width: 760px)" srcset="https://raw.githubusercontent.com/NavidBroumandfar/statagent/7f8d220bbf901ed23b8f4cfc43d6307298766bc7/docs/visuals/workflow-mobile.svg">
  <img width="100%" src="https://raw.githubusercontent.com/NavidBroumandfar/statagent/7f8d220bbf901ed23b8f4cfc43d6307298766bc7/docs/visuals/workflow.svg" alt="The default demo uses rules to select a statistical method. The report separates successful and failed analyses.">
</picture>

## Compare the recommendation with a known baseline

After the [local installation](https://github.com/NavidBroumandfar/statagent/blob/main/README.md), run the [portfolio example](https://github.com/NavidBroumandfar/statagent/blob/main/examples/portfolio_demo.py) from the repository root.

```bash
python examples/portfolio_demo.py
```

1. Check the input. The example uses a fixed random seed of 42 and draws 100 negative binomial observations with parameters `n=10` and `p=0.3`.
2. Read the report for the goal `understand_distribution`. Look for the method selected by the rules. The example prints an extra statistics section when the negative binomial analysis is available.
3. Compare the reported mean and variance with the baseline computed from the generating parameters. Inspect the size of the difference before drawing a conclusion.

The example uses `use_llm=False`. A match here illustrates how the selection rules behave on one synthetic sample. For a stronger test, try samples from several distributions and record when the selector chooses poorly.
