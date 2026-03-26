# Multi-City Lighting Optimization

A Python implementation of Constraint Satisfaction Problem (CSP) solvers for urban lighting optimization using graph coloring.

## Problem Statement

Model city lighting as a graph coloring problem where:
- **Cities** = vertices/nodes
- **Roads** = edges (adjacent cities cannot share the same lighting frequency/color)
- **Colors** = available lighting frequencies

## Features

- **Map Generation**: Creates random planar city maps using Delaunay Triangulation
- **CSP Solvers**:
  - Basic Backtracking
  - Backtracking with MCV (Most Constrained Variable) + LCV (Least Constraining Value) heuristics
  - Backtracking with AC-3 (Arc Consistency) algorithm
- **Performance Metrics**: Tracks backtracks, assignments, arc revisions, and execution time
- **Visualization**: Renders city maps with color-coded solutions

