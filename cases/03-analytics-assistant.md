# Case 3: Analytics Assistant

**Type:** implementation (chart components) and conceptual mockup.

## Context and objective

An analytical assistant answered mostly in text, which made comparisons, distributions and trends hard to see. The goal was to bring charts into the answers without changing the existing analysis, and to state limits clearly.

## Architecture

A chat front end with a chart renderer, fed by structured blocks that the answer carries.

## My contribution

**Individually:** I implemented and evolved the chart presentation layer: interpretation and normalization of chart blocks, routing to the visualization component, and handling of chart type and quantity.

**Collectively:** the components were integrated into the assistant's codebase.

## Technical decision

Treat visualization as part of the answer contract. When the data does not support the requested chart, explain why and propose an alternative instead of forcing the shape.

## Technologies

Front-end charting components and structured response blocks.

## Deliveries

- Chart rendering for evolution and distribution answers
- Adaptation messages when the data does not support the requested chart

## Conceptual mockup

![Chart responses, conceptual mockup](../assets/analytics-assistant/chart-responses-mockup-conceptual.png)

*Conceptual mockup with a fictional interface and fictional data. It illustrates the idea and is not a screenshot of the product.*
