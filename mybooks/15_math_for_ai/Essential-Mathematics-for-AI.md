- [Preface](#preface)
  - [What is new in this edition](#what-is-new-in-this-edition)
  - [How to use this book](#how-to-use-this-book)
- [Numbers, Sets, and Logic](#numbers-sets-and-logic)
  - [Introduction](#introduction)
    - [Why start here?](#why-start-here)
    - [What you will learn](#what-you-will-learn)
    - [How to read this chapter](#how-to-read-this-chapter)
  - [Types of Numbers](#types-of-numbers)
    - [Natural numbers and whole numbers](#natural-numbers-and-whole-numbers)
    - [Integers](#integers)
    - [Rational numbers](#rational-numbers)
    - [Irrational and real numbers](#irrational-and-real-numbers)
    - [Complex numbers](#complex-numbers)
    - [Summary of the number systems](#summary-of-the-number-systems)
    - [Useful notation: absolute value, intervals, and sums](#useful-notation-absolute-value-intervals-and-sums)
    - [How computers store numbers](#how-computers-store-numbers)
  - [Sets and Set Notation](#sets-and-set-notation)
    - [Ways of describing a set](#ways-of-describing-a-set)
    - [Cardinality and subsets](#cardinality-and-subsets)
    - [Set operations](#set-operations)
    - [Power sets and Cartesian products](#power-sets-and-cartesian-products)
    - [Relations and functions](#relations-and-functions)
    - [Sets in practice: similarity between sets](#sets-in-practice-similarity-between-sets)
  - [Logic and Propositions](#logic-and-propositions)
    - [Logical connectives](#logical-connectives)
    - [Truth tables](#truth-tables)
    - [Implication and related statements](#implication-and-related-statements)
    - [Logical equivalence and De Morgan’s laws](#logical-equivalence-and-de-morgans-laws)
    - [Predicates and quantifiers](#predicates-and-quantifiers)
    - [A glimpse of proof](#a-glimpse-of-proof)
    - [From logic to circuits and neurons](#from-logic-to-circuits-and-neurons)
  - [Applications in AI](#applications-in-ai)
    - [Numbers: preprocessing and encoding](#numbers-preprocessing-and-encoding)
    - [Sets: labels, classification, and one-hot encoding](#sets-labels-classification-and-one-hot-encoding)
    - [Sets: evaluating a classifier](#sets-evaluating-a-classifier)
    - [Logic: rules, keywords, and spam detection](#logic-rules-keywords-and-spam-detection)
    - [Logic: decision trees and expert systems](#logic-decision-trees-and-expert-systems)
    - [Putting it together](#putting-it-together)
  - [Code Lab: Numbers, Sets, and Logic in Python](#code-lab-numbers-sets-and-logic-in-python)
    - [Lab 1: Numbers and floating-point arithmetic](#lab-1-numbers-and-floating-point-arithmetic)
    - [Lab 2: Sets](#lab-2-sets)
    - [Lab 3: Logic and a single neuron](#lab-3-logic-and-a-single-neuron)
    - [Lab 4: Preprocessing and evaluation](#lab-4-preprocessing-and-evaluation)
    - [Lab exercises](#lab-exercises)
  - [Common Mistakes to Avoid](#common-mistakes-to-avoid)
  - [Summary](#summary)
    - [Key terms](#key-terms)
  - [Exercises](#exercises)
    - [Answers to selected exercises](#answers-to-selected-exercises)
  - [References](#references)
- [Arithmetic and Order of Operations](#arithmetic-and-order-of-operations)
  - [Introduction](#introduction-1)
    - [Why start here?](#why-start-here-1)
    - [What you will learn](#what-you-will-learn-1)
    - [How to read this chapter](#how-to-read-this-chapter-1)
  - [Basic Arithmetic Operations](#basic-arithmetic-operations)
    - [The four operations](#the-four-operations)
    - [Laws of arithmetic](#laws-of-arithmetic)
    - [Division by zero](#division-by-zero)
    - [Integer division and remainders](#integer-division-and-remainders)
    - [Exponents and roots](#exponents-and-roots)
    - [Logarithms](#logarithms)
    - [Scientific notation and estimation](#scientific-notation-and-estimation)
  - [Order of Operations](#order-of-operations)
    - [The rules](#the-rules)
    - [Exponents: a special case](#exponents-a-special-case)
    - [Fraction bars and radicals](#fraction-bars-and-radicals)
    - [Order of operations in code](#order-of-operations-in-code)
  - [Working with Negative Numbers](#working-with-negative-numbers)
    - [Opposites and the number line](#opposites-and-the-number-line)
    - [Adding and subtracting](#adding-and-subtracting)
    - [Multiplying and dividing](#multiplying-and-dividing)
    - [Powers and absolute values of negatives](#powers-and-absolute-values-of-negatives)
    - [Negative numbers and remainders](#negative-numbers-and-remainders)
  - [Applications in AI](#applications-in-ai-1)
    - [Weighted sums: the artificial neuron](#weighted-sums-the-artificial-neuron)
    - [Loss functions: squares and absolute values](#loss-functions-squares-and-absolute-values)
    - [Logarithms and numerical stability](#logarithms-and-numerical-stability)
    - [Integer division and remainders: batching and indexing](#integer-division-and-remainders-batching-and-indexing)
    - [Exponentials: decaying learning rates](#exponentials-decaying-learning-rates)
    - [Back-of-the-envelope estimates](#back-of-the-envelope-estimates)
    - [Putting it together](#putting-it-together-1)
  - [Code Lab: Arithmetic and Order of Operations in Python](#code-lab-arithmetic-and-order-of-operations-in-python)
    - [Lab 1: Arithmetic operations](#lab-1-arithmetic-operations)
    - [Lab 2: A tool that shows the order of operations](#lab-2-a-tool-that-shows-the-order-of-operations)
    - [Lab 3: Negative numbers and remainders](#lab-3-negative-numbers-and-remainders)
    - [Lab 4: Arithmetic in AI code](#lab-4-arithmetic-in-ai-code)
    - [Lab exercises](#lab-exercises-1)
  - [Common Mistakes to Avoid](#common-mistakes-to-avoid-1)
  - [Summary](#summary-1)
    - [Key terms](#key-terms-1)
  - [Exercises](#exercises-1)
    - [Answers to exercises](#answers-to-exercises)
  - [References](#references-1)
- [Fractions, Decimals, and Percents](#fractions-decimals-and-percents)
  - [Introduction](#introduction-2)
    - [Why start here?](#why-start-here-2)
    - [What you will learn](#what-you-will-learn-2)
    - [How to read this chapter](#how-to-read-this-chapter-2)
  - [Understanding Fractions](#understanding-fractions)
    - [Types of fractions](#types-of-fractions)
    - [Equivalent fractions and simplifying](#equivalent-fractions-and-simplifying)
    - [Comparing fractions](#comparing-fractions)
    - [Operations with fractions](#operations-with-fractions)
    - [Pooling fractions: why averages of rates can mislead](#pooling-fractions-why-averages-of-rates-can-mislead)
    - [Fractions as probabilities](#fractions-as-probabilities)
  - [Understanding Decimals](#understanding-decimals)
    - [Converting fractions to decimals](#converting-fractions-to-decimals)
    - [Converting repeating decimals to fractions](#converting-repeating-decimals-to-fractions)
    - [Rounding and significant figures](#rounding-and-significant-figures)
    - [Floating-point considerations](#floating-point-considerations)
  - [Understanding Percents](#understanding-percents)
    - [Converting percents, decimals, and fractions](#converting-percents-decimals-and-fractions)
    - [Finding a percent of a quantity](#finding-a-percent-of-a-quantity)
    - [Percent change](#percent-change)
    - [Applications in reporting](#applications-in-reporting)
  - [Converting Among the Three Forms](#converting-among-the-three-forms)
  - [Applications in AI](#applications-in-ai-2)
    - [Splitting the data](#splitting-the-data)
    - [Dropout and scaling](#dropout-and-scaling)
    - [Combining models: weights as fractions](#combining-models-weights-as-fractions)
    - [Scaling features to a fraction of the range](#scaling-features-to-a-fraction-of-the-range)
    - [Estimating probabilities from counts: smoothing](#estimating-probabilities-from-counts-smoothing)
    - [Quantization: percent reduction in memory](#quantization-percent-reduction-in-memory)
    - [Reporting probabilities as percents](#reporting-probabilities-as-percents)
    - [Putting it together](#putting-it-together-2)
  - [Code Lab: Fractions, Decimals, and Percents in Python](#code-lab-fractions-decimals-and-percents-in-python)
    - [Lab 1: Fractions](#lab-1-fractions)
    - [Lab 2: Decimals and rounding](#lab-2-decimals-and-rounding)
    - [Lab 3: Floating point and safe comparison](#lab-3-floating-point-and-safe-comparison)
    - [Lab 4: Percents and AI](#lab-4-percents-and-ai)
    - [Lab exercises](#lab-exercises-2)
  - [Common Mistakes to Avoid](#common-mistakes-to-avoid-2)
  - [Summary](#summary-2)
    - [Key terms](#key-terms-2)
  - [Exercises](#exercises-2)
    - [Answers to exercises](#answers-to-exercises-1)
  - [References](#references-2)
- [Ratios and Proportions](#ratios-and-proportions)
  - [Introduction](#introduction-3)
    - [Why start here?](#why-start-here-3)
    - [What you will learn](#what-you-will-learn-3)
    - [How to read this chapter](#how-to-read-this-chapter-3)
  - [Understanding Ratios](#understanding-ratios)
    - [Three kinds of comparison](#three-kinds-of-comparison)
    - [Simplifying ratios](#simplifying-ratios)
    - [Equivalent ratios and scaling](#equivalent-ratios-and-scaling)
    - [Comparing and combining ratios](#comparing-and-combining-ratios)
    - [Rates and unit rates](#rates-and-unit-rates)
    - [Ratios, fractions, and percents](#ratios-fractions-and-percents)
    - [Odds and probability](#odds-and-probability)
    - [Comparing two groups: difference, relative risk, and odds ratio](#comparing-two-groups-difference-relative-risk-and-odds-ratio)
  - [Understanding Proportions](#understanding-proportions)
    - [Definition and cross-multiplication](#definition-and-cross-multiplication)
    - [Solving proportions](#solving-proportions)
    - [Direct and inverse proportion](#direct-and-inverse-proportion)
    - [Dividing a quantity in a given ratio](#dividing-a-quantity-in-a-given-ratio)
    - [Weighted averages and mixtures](#weighted-averages-and-mixtures)
    - [Scaling images and aspect ratio](#scaling-images-and-aspect-ratio)
    - [Unit conversion as multiplying by ratios](#unit-conversion-as-multiplying-by-ratios)
    - [When proportional reasoning fails](#when-proportional-reasoning-fails)
  - [Ratios and Fairness](#ratios-and-fairness)
  - [Applications in AI](#applications-in-ai-3)
    - [Class imbalance and class weights](#class-imbalance-and-class-weights)
    - [Splits that keep the ratio: stratification](#splits-that-keep-the-ratio-stratification)
    - [Resampling to change a ratio](#resampling-to-change-a-ratio)
    - [Learning rate and batch size](#learning-rate-and-batch-size)
    - [Tokens per parameter](#tokens-per-parameter)
    - [Compression ratios](#compression-ratios)
    - [Signal-to-noise ratio and decibels](#signal-to-noise-ratio-and-decibels)
    - [Putting it together](#putting-it-together-3)
  - [Code Lab: Ratios and Proportions in Python](#code-lab-ratios-and-proportions-in-python)
    - [Lab 1: Ratios](#lab-1-ratios)
    - [Lab 2: Odds, log-odds, and updating beliefs](#lab-2-odds-log-odds-and-updating-beliefs)
    - [Lab 3: Proportions and scaling](#lab-3-proportions-and-scaling)
    - [Lab 4: Imbalance, resampling, and fairness](#lab-4-imbalance-resampling-and-fairness)
    - [Lab exercises](#lab-exercises-3)
  - [Common Mistakes to Avoid](#common-mistakes-to-avoid-3)
  - [Summary](#summary-3)
    - [Key terms](#key-terms-3)
  - [Exercises](#exercises-3)
    - [Answers to exercises](#answers-to-exercises-2)
  - [References](#references-3)
- [Basic Algebra and Equations](#basic-algebra-and-equations)
  - [Introduction](#introduction-4)
    - [Why start here?](#why-start-here-4)
    - [What you will learn](#what-you-will-learn-4)
    - [How to read this chapter](#how-to-read-this-chapter-4)
  - [Variables and Expressions](#variables-and-expressions)
    - [Evaluating expressions](#evaluating-expressions)
    - [Like terms and the distributive law](#like-terms-and-the-distributive-law)
    - [Factoring](#factoring)
  - [Solving Linear Equations](#solving-linear-equations)
    - [No solution and infinitely many solutions](#no-solution-and-infinitely-many-solutions)
    - [Solving a formula for one variable](#solving-a-formula-for-one-variable)
  - [Systems of Linear Equations](#systems-of-linear-equations)
    - [Elimination and substitution](#elimination-and-substitution)
    - [Graphical interpretation and special cases](#graphical-interpretation-and-special-cases)
    - [Matrix form and the determinant](#matrix-form-and-the-determinant)
    - [Fitting lines, curves, and weights](#fitting-lines-curves-and-weights)
  - [Quadratic Equations](#quadratic-equations)
    - [Factoring and the zero-product rule](#factoring-and-the-zero-product-rule)
    - [The quadratic formula and the discriminant](#the-quadratic-formula-and-the-discriminant)
    - [The vertex](#the-vertex)
    - [Quadratics on a computer](#quadratics-on-a-computer)
  - [Applications in AI](#applications-in-ai-4)
    - [Linear models](#linear-models)
    - [Features as algebraic transformations](#features-as-algebraic-transformations)
    - [Constrained optimization](#constrained-optimization)
    - [Embeddings: algebra with vectors](#embeddings-algebra-with-vectors)
  - [Code Lab: Algebra in Python](#code-lab-algebra-in-python)
    - [Lab 1: Expressions](#lab-1-expressions)
    - [Lab 2: Linear equations](#lab-2-linear-equations)
    - [Lab 3: Systems of equations](#lab-3-systems-of-equations)
    - [Lab 4: Quadratics and optimization](#lab-4-quadratics-and-optimization)
    - [Lab exercises](#lab-exercises-4)
  - [Common Mistakes to Avoid](#common-mistakes-to-avoid-4)
  - [Summary](#summary-4)
    - [Key terms](#key-terms-4)
  - [Exercises](#exercises-4)
    - [Answers to exercises](#answers-to-exercises-3)
  - [References](#references-4)
- [Functions and Graphs](#functions-and-graphs)
  - [Introduction](#introduction-5)
    - [Why start here?](#why-start-here-5)
    - [What you will learn](#what-you-will-learn-5)
    - [How to read this chapter](#how-to-read-this-chapter-5)
  - [Definition of a Function](#definition-of-a-function)
    - [The vertical line test](#the-vertical-line-test)
    - [Domains](#domains)
    - [Piecewise functions](#piecewise-functions)
    - [Composition](#composition)
    - [Inverse functions](#inverse-functions)
    - [Symmetry: even and odd functions](#symmetry-even-and-odd-functions)
  - [Types of Functions](#types-of-functions)
    - [Linear functions](#linear-functions)
    - [Quadratic functions](#quadratic-functions)
    - [Exponential functions](#exponential-functions)
    - [Logarithmic functions](#logarithmic-functions)
    - [Trigonometric functions](#trigonometric-functions)
    - [Rational functions](#rational-functions)
  - [Graphing Functions](#graphing-functions)
    - [From a table of values to a graph](#from-a-table-of-values-to-a-graph)
    - [Features to look for](#features-to-look-for)
    - [Rate of change](#rate-of-change)
  - [Function Transformations](#function-transformations)
  - [Applications in AI](#applications-in-ai-5)
    - [Activation functions](#activation-functions)
    - [Loss functions as functions of the prediction](#loss-functions-as-functions-of-the-prediction)
    - [Probability density functions](#probability-density-functions)
    - [Why depth needs nonlinearity: XOR revisited](#why-depth-needs-nonlinearity-xor-revisited)
  - [Code Lab: Functions and Graphs in Python](#code-lab-functions-and-graphs-in-python)
    - [Lab 1: Functions, composition, and inverses](#lab-1-functions-composition-and-inverses)
    - [Lab 2: Plotting](#lab-2-plotting)
    - [Lab 3: Transformations and rates of change](#lab-3-transformations-and-rates-of-change)
    - [Lab 4: Functions in AI](#lab-4-functions-in-ai)
    - [Lab exercises](#lab-exercises-5)
  - [Common Mistakes to Avoid](#common-mistakes-to-avoid-5)
  - [Summary](#summary-5)
    - [Key terms](#key-terms-5)
  - [Exercises](#exercises-5)
    - [Answers to exercises](#answers-to-exercises-4)
  - [References](#references-5)
- [Basic Algebraic Manipulations](#basic-algebraic-manipulations)
  - [Introduction](#introduction-6)
    - [Why start here?](#why-start-here-6)
    - [What you will learn](#what-you-will-learn-6)
    - [How to read this chapter](#how-to-read-this-chapter-6)
  - [Expressions and Special Products](#expressions-and-special-products)
    - [Expanding products](#expanding-products)
    - [Special products](#special-products)
  - [Simplifying Expressions](#simplifying-expressions)
    - [Exponents](#exponents)
    - [Radicals](#radicals)
    - [Rational expressions](#rational-expressions)
  - [Solving Equations](#solving-equations)
    - [Safe and unsafe operations](#safe-and-unsafe-operations)
    - [Rational equations](#rational-equations)
    - [Radical equations](#radical-equations)
    - [Equations in quadratic form](#equations-in-quadratic-form)
  - [Factoring](#factoring-1)
  - [Working with Inequalities](#working-with-inequalities)
    - [Notation and rules](#notation-and-rules)
    - [Quadratic and rational inequalities](#quadratic-and-rational-inequalities)
    - [Several inequalities at once: feasible regions](#several-inequalities-at-once-feasible-regions)
  - [Applications in AI](#applications-in-ai-6)
    - [Least squares by completing the square](#least-squares-by-completing-the-square)
    - [Squared distances by expansion](#squared-distances-by-expansion)
    - [The variance formula and numerical cancellation](#the-variance-formula-and-numerical-cancellation)
    - [Equivalent forms and numerical stability](#equivalent-forms-and-numerical-stability)
  - [Code Lab: Algebraic Manipulation in Python](#code-lab-algebraic-manipulation-in-python)
    - [Lab 1: Expanding, factoring, and testing identities](#lab-1-expanding-factoring-and-testing-identities)
    - [Lab 2: Rational expressions and extraneous solutions](#lab-2-rational-expressions-and-extraneous-solutions)
    - [Lab 3: Inequalities](#lab-3-inequalities)
    - [Lab 4: Algebra that makes AI computations work](#lab-4-algebra-that-makes-ai-computations-work)
    - [Lab exercises](#lab-exercises-6)
  - [Common Mistakes to Avoid](#common-mistakes-to-avoid-6)
  - [Summary](#summary-6)
    - [Key terms](#key-terms-6)
  - [Exercises](#exercises-6)
    - [Answers to exercises](#answers-to-exercises-5)
  - [References](#references-6)
- [Coordinate Systems and Graphs](#coordinate-systems-and-graphs)
  - [Introduction](#introduction-7)
    - [Why start here?](#why-start-here-7)
    - [What you will learn](#what-you-will-learn-7)
    - [How to read this chapter](#how-to-read-this-chapter-7)
  - [The Cartesian Plane](#the-cartesian-plane)
    - [Three dimensions and many dimensions](#three-dimensions-and-many-dimensions)
    - [Two conventions for “up”](#two-conventions-for-up)
  - [Plotting Points and Distance](#plotting-points-and-distance)
    - [The distance formula](#the-distance-formula)
    - [Other distances](#other-distances)
    - [Midpoint and interpolation](#midpoint-and-interpolation)
  - [Graphs of Equations](#graphs-of-equations)
    - [Circles](#circles)
    - [Ellipses](#ellipses)
  - [Coordinate Geometry](#coordinate-geometry)
    - [Slope and the equations of a line](#slope-and-the-equations-of-a-line)
    - [Parallel and perpendicular lines](#parallel-and-perpendicular-lines)
    - [Distance from a point to a line](#distance-from-a-point-to-a-line)
    - [Intersection of lines](#intersection-of-lines)
    - [Area of a polygon](#area-of-a-polygon)
  - [Other Coordinate Systems](#other-coordinate-systems)
    - [Polar coordinates](#polar-coordinates)
    - [Normalized coordinates](#normalized-coordinates)
  - [Applications in AI](#applications-in-ai-7)
    - [Feature space, nearest neighbors, and scaling](#feature-space-nearest-neighbors-and-scaling)
    - [Decision boundaries and margins](#decision-boundaries-and-margins)
    - [Bounding boxes and intersection over union](#bounding-boxes-and-intersection-over-union)
    - [Geometry in many dimensions](#geometry-in-many-dimensions)
    - [Putting it together](#putting-it-together-4)
  - [Code Lab: Coordinates and Geometry in Python](#code-lab-coordinates-and-geometry-in-python)
    - [Lab 1: Points and distances](#lab-1-points-and-distances)
    - [Lab 2: Lines, circles, and areas](#lab-2-lines-circles-and-areas)
    - [Lab 3: Polar coordinates, image coordinates, and boxes](#lab-3-polar-coordinates-image-coordinates-and-boxes)
    - [Lab 4: Geometry in AI](#lab-4-geometry-in-ai)
    - [Lab exercises](#lab-exercises-7)
  - [Common Mistakes to Avoid](#common-mistakes-to-avoid-7)
  - [Summary](#summary-7)
    - [Key terms](#key-terms-7)
  - [Exercises](#exercises-7)
    - [Answers to exercises](#answers-to-exercises-6)
  - [References](#references-7)
- [Inequalities and Absolute Values](#inequalities-and-absolute-values)
  - [Introduction](#introduction-8)
    - [Why start here?](#why-start-here-8)
    - [What you will learn](#what-you-will-learn-8)
    - [How to read this chapter](#how-to-read-this-chapter-8)
  - [Linear Inequalities](#linear-inequalities)
    - [What is allowed](#what-is-allowed)
    - [Words to inequalities](#words-to-inequalities)
    - [Compound inequalities](#compound-inequalities)
  - [Graphing Inequalities](#graphing-inequalities)
    - [One variable](#one-variable)
    - [Two variables: half-planes](#two-variables-half-planes)
    - [Systems of inequalities and feasible regions](#systems-of-inequalities-and-feasible-regions)
  - [Absolute Value Concepts](#absolute-value-concepts)
    - [Definition and meaning](#definition-and-meaning)
    - [Absolute-value equations](#absolute-value-equations)
    - [Absolute-value inequalities](#absolute-value-inequalities)
    - [Absolute-value functions](#absolute-value-functions)
  - [Fundamental Inequalities](#fundamental-inequalities)
    - [The triangle inequality](#the-triangle-inequality)
    - [The Cauchy–Schwarz inequality](#the-cauchyschwarz-inequality)
    - [Means: harmonic, geometric, arithmetic](#means-harmonic-geometric-arithmetic)
  - [Applications in AI](#applications-in-ai-8)
    - [Tolerance and approximate equality](#tolerance-and-approximate-equality)
    - [Absolute versus squared error](#absolute-versus-squared-error)
    - [L1 and L2 regularization: why the lasso gives zeros](#l1-and-l2-regularization-why-the-lasso-gives-zeros)
    - [Margins and constraints](#margins-and-constraints)
    - [Clipping](#clipping)
    - [Intervals as absolute-value statements](#intervals-as-absolute-value-statements)
    - [Putting it together](#putting-it-together-5)
  - [Code Lab: Inequalities and Absolute Values in Python](#code-lab-inequalities-and-absolute-values-in-python)
    - [Lab 1: Inequalities, half-planes, and a linear program](#lab-1-inequalities-half-planes-and-a-linear-program)
    - [Lab 2: Absolute values and tolerance](#lab-2-absolute-values-and-tolerance)
    - [Lab 3: Losses, regularization, and clipping](#lab-3-losses-regularization-and-clipping)
    - [Lab 4: Inequalities in AI](#lab-4-inequalities-in-ai)
    - [Lab exercises](#lab-exercises-8)
  - [Common Mistakes to Avoid](#common-mistakes-to-avoid-8)
  - [Summary](#summary-8)
    - [Key terms](#key-terms-8)
  - [Exercises](#exercises-8)
    - [Answers to exercises](#answers-to-exercises-7)
  - [References](#references-8)
- [Sequences and Series](#sequences-and-series)
  - [Introduction](#introduction-9)
    - [Why start here?](#why-start-here-9)
    - [What you will learn](#what-you-will-learn-9)
    - [How to read this chapter](#how-to-read-this-chapter-9)
  - [Sequences](#sequences)
    - [What is a sequence?](#what-is-a-sequence)
    - [Explicit and recursive definitions](#explicit-and-recursive-definitions)
    - [Increasing, bounded, and convergent sequences](#increasing-bounded-and-convergent-sequences)
    - [Sigma notation](#sigma-notation)
  - [Arithmetic Sequences](#arithmetic-sequences)
    - [Constant differences](#constant-differences)
    - [The sum of an arithmetic sequence](#the-sum-of-an-arithmetic-sequence)
  - [Geometric Sequences](#geometric-sequences)
    - [Constant ratios](#constant-ratios)
    - [The sum of a geometric sequence](#the-sum-of-a-geometric-sequence)
    - [Loans and the geometric series](#loans-and-the-geometric-series)
    - [Arithmetic versus geometric](#arithmetic-versus-geometric)
  - [Infinite Series and Convergence](#infinite-series-and-convergence)
    - [Partial sums](#partial-sums)
    - [Geometric series](#geometric-series)
    - [The divergence test](#the-divergence-test)
    - [The harmonic series and $`p`$-series](#the-harmonic-series-and-p-series)
    - [Telescoping series](#telescoping-series)
    - [Alternating series and the ratio test](#alternating-series-and-the-ratio-test)
    - [Series that define functions](#series-that-define-functions)
  - [Applications in AI](#applications-in-ai-9)
    - [Discounted return in reinforcement learning](#discounted-return-in-reinforcement-learning)
    - [Learning-rate schedules](#learning-rate-schedules)
    - [Gradient descent on a quadratic is a geometric sequence](#gradient-descent-on-a-quadratic-is-a-geometric-sequence)
    - [Momentum and exponential moving averages](#momentum-and-exponential-moving-averages)
    - [Positional encodings](#positional-encodings)
    - [Sequences in data](#sequences-in-data)
    - [Putting it together](#putting-it-together-6)
  - [Code Lab: Sequences and Series in Python](#code-lab-sequences-and-series-in-python)
    - [Lab 1: Sequences, arithmetic and geometric sums](#lab-1-sequences-arithmetic-and-geometric-sums)
    - [Lab 2: Partial sums and convergence](#lab-2-partial-sums-and-convergence)
    - [Lab 3: Sequences and series in AI](#lab-3-sequences-and-series-in-ai)
    - [Lab 4: Sequences in data](#lab-4-sequences-in-data)
    - [Lab exercises](#lab-exercises-9)
  - [Common Mistakes to Avoid](#common-mistakes-to-avoid-9)
  - [Summary](#summary-9)
    - [Key terms](#key-terms-9)
  - [Exercises](#exercises-9)
    - [Answers to exercises](#answers-to-exercises-8)
  - [References](#references-9)
- [Word Problems and Mathematical Modeling](#word-problems-and-mathematical-modeling)
  - [Introduction](#introduction-10)
    - [The modeling cycle](#the-modeling-cycle)
    - [What you will learn](#what-you-will-learn-10)
  - [Steps in Solving Word Problems](#steps-in-solving-word-problems)
    - [Translating words into mathematics](#translating-words-into-mathematics)
    - [Problems with two unknowns](#problems-with-two-unknowns)
    - [Units and checking](#units-and-checking)
  - [Constructing Mathematical Models](#constructing-mathematical-models)
    - [Linear and exponential models](#linear-and-exponential-models)
    - [Quadratic and piecewise models](#quadratic-and-piecewise-models)
    - [Choosing a model](#choosing-a-model)
    - [Fitting a model to data](#fitting-a-model-to-data)
    - [Assumptions, sensitivity, and the danger of extrapolation](#assumptions-sensitivity-and-the-danger-of-extrapolation)
  - [Common Types of Word Problems](#common-types-of-word-problems)
    - [Motion problems](#motion-problems)
    - [Mixture problems](#mixture-problems)
    - [Work problems](#work-problems)
    - [Percentage problems](#percentage-problems)
    - [Cost, revenue, and break-even](#cost-revenue-and-break-even)
    - [Growth, interest, and optimization](#growth-interest-and-optimization)
  - [Applications in AI](#applications-in-ai-10)
    - [Regression: a model that is learned](#regression-a-model-that-is-learned)
    - [Language: n-gram models](#language-n-gram-models)
    - [Route planning](#route-planning)
    - [Resources and costs: how long, how much?](#resources-and-costs-how-long-how-much)
    - [Experiments: A/B tests](#experiments-ab-tests)
    - [Word problems as an AI benchmark](#word-problems-as-an-ai-benchmark)
  - [Code Lab: Modeling and Word Problems in Python](#code-lab-modeling-and-word-problems-in-python)
    - [Lab 1: Word problems solved exactly](#lab-1-word-problems-solved-exactly)
    - [Lab 2: Fitting and comparing models](#lab-2-fitting-and-comparing-models)
    - [Lab 3: Optimization, constraints, and routes](#lab-3-optimization-constraints-and-routes)
    - [Lab 4: Modeling for AI](#lab-4-modeling-for-ai)
    - [Lab exercises](#lab-exercises-10)
  - [Common Mistakes to Avoid](#common-mistakes-to-avoid-10)
  - [Summary](#summary-10)
    - [Key terms](#key-terms-10)
  - [Practice Problems and Exercises](#practice-problems-and-exercises)
    - [Answers to exercises](#answers-to-exercises-9)
  - [References](#references-10)
- [Key Results at a Glance](#app:formulas)
  - [Chapter 1: Numbers, Sets, and Logic](#chapter-1-numbers-sets-and-logic)
  - [Chapter 2: Arithmetic and Order of Operations](#chapter-2-arithmetic-and-order-of-operations)
  - [Chapter 3: Fractions, Decimals, and Percents](#chapter-3-fractions-decimals-and-percents)
  - [Chapter 4: Ratios and Proportions](#chapter-4-ratios-and-proportions)
  - [Chapter 5: Basic Algebra and Equations](#chapter-5-basic-algebra-and-equations)
  - [Chapter 6: Functions and Graphs](#chapter-6-functions-and-graphs)
  - [Chapter 7: Basic Algebraic Manipulations](#chapter-7-basic-algebraic-manipulations)
  - [Chapter 8: Coordinate Systems and Graphs](#chapter-8-coordinate-systems-and-graphs)
  - [Chapter 9: Inequalities and Absolute Values](#chapter-9-inequalities-and-absolute-values)
  - [Chapter 10: Sequences and Series](#chapter-10-sequences-and-series)
  - [Chapter 11: Word Problems and Mathematical Modeling](#chapter-11-word-problems-and-mathematical-modeling)
- [Notation and Symbols](#app:notation)
  - [The Greek alphabet](#the-greek-alphabet)
- [Python Setup and the Companion Repository](#app:repo)
  - [Setting up](#setting-up)
  - [What each chapter folder contains](#what-each-chapter-folder-contains)
  - [Chapters, topics, and AI connections](#chapters-topics-and-ai-connections)
  - [Where to go next](#where-to-go-next)
- [Glossary](#glossary)
- [Bibliography](#bibliography)

\# The Essential Mathematics for AI

\*\*Saman Siadati\*\*, September 2026

**The Essential Mathematics for AI**\
© 2026 Saman Siadati\
Revised edition, September 2026\
DOI: <https://doi.org/10.5281/zenodo.25406910>

# Preface

The field of artificial intelligence (AI) is growing at a remarkable pace, and with it grows the need for a solid understanding of the mathematics and statistics that form its backbone. This book, *The Essential Mathematics for AI*, was written with a clear purpose: to give learners a practical and rigorous path from the basic ideas of mathematics to the tools that power modern machine learning.

Allow me to share a bit of my own journey. I graduated with a Bachelor of Applied Mathematics more than twenty years ago. Early in my career, I applied my mathematical background as a statistical data analyst on various software projects. Over time, I became involved in data mining initiatives and later transitioned into the role of a data scientist. Along this path, I came to realize just how essential a solid grounding in mathematics and statistics is—not only for understanding AI systems, but also for making meaningful contributions in practical AI applications. This experience inspired me to write a book that helps others build that foundation efficiently and effectively.

### What is new in this edition

The first edition, published in 2021, was deliberately concise. This revised edition retains the broad progression from numbers and logic to calculus, linear algebra, probability, and statistics, while developing the topics in greater depth:

- **Longer, deeper chapters.** Each topic is developed from first principles, with precise definitions, derivations, and intuition, and then extended to more advanced material that practitioners actually need.

- **More worked examples.** Every idea is illustrated with step-by-step examples, from small hand calculations to realistic AI scenarios.

- **Code throughout.** Python implementations, mostly with NumPy, show how each concept behaves on a real computer, including the pitfalls of finite-precision arithmetic and numerical stability.

- **Exercises with answers.** Every chapter ends with problems at several levels, from short checks of understanding to challenge questions, together with solutions so that you can verify your work.

- **A companion GitHub repository.** All code, notebooks, and exercise material can be downloaded, run, and modified. The repository is available at <https://github.com/samansiadati/Essential-Mathematics-for-AI>.

- **Clear links to AI.** Each chapter shows where its ideas appear in machine learning, using coloured boxes for definitions, examples, AI connections, and common pitfalls.

### How to use this book

You can read the book from beginning to end, or jump to the chapters you need. If you are new to the subject, start with Part I and work through the examples and exercises in order. If you already have some background, use the early chapters as a refresher and focus on the advanced sections and the code. I strongly recommend running the code and changing it: experimenting is the fastest way to turn a formula into understanding.

I hope this book serves as a useful companion on your journey, helping you gain confidence and direction as you progress toward more advanced topics in AI and machine learning.

You are free to copy, share, and use any part of this book as you need. If you find it useful, I kindly ask that you cite it—only if you wish. This work is provided freely to support your learning and development in AI.

<div class="flushright">

**Saman Siadati**\
September 2026

</div>

# Numbers, Sets, and Logic

## Introduction

Mathematics forms the underlying structure of many fields, and in artificial intelligence (AI) it acts as a foundational tool for modeling, abstraction, and reasoning. Every AI system, from a simple spam filter to a large neural network, is at its core a collection of mathematical objects—numbers, collections of numbers, and rules for transforming them—implemented on a computer. The journey into AI therefore begins with three humble but powerful ideas: **numbers**, **sets**, and **logic**.

Numbers help us quantify and measure. Sets organize collections of objects or data. Logic gives us the rules by which statements can be combined, tested, and proved, and so allows a machine to make decisions according to formal rules. Without these elements, designing algorithms, structuring data, or performing any kind of automated reasoning would be nearly impossible.

### Why start here?

A common temptation for newcomers is to jump straight to neural networks or gradient descent. Yet most of the confusion beginners experience in later chapters can be traced back to gaps in these fundamentals. Why does a model trained on `float16` numbers behave differently from one trained on `float64`? What exactly is a “feature space”? Why can a single neuron compute AND and OR but not XOR? The answers lie in the material of this chapter.

### What you will learn

By the end of this chapter you should be able to:

- distinguish the main number systems ($`\mathbb{N}`$, $`\mathbb{Z}`$, $`\mathbb{Q}`$, $`\mathbb{R}`$, $`\mathbb{C}`$) and explain how computers approximate them;

- read and write set notation, perform set operations, and compute cardinalities and similarity measures between sets;

- build and evaluate compound logical statements with truth tables, and use quantifiers to express general rules;

- recognize how these ideas appear in concrete AI tasks such as data preprocessing, classification, rule-based systems, decision trees, and evaluation metrics.

### How to read this chapter

Each section follows the same pattern: a short explanation, precise definitions in blue boxes, worked examples in gray boxes, and “AI Connection” boxes in green that show where the idea is used in practice. Red boxes warn about common mistakes. Exercises at the end of the chapter, with answers, let you check your understanding.

## Types of Numbers

The concept of numbers has evolved over centuries to accommodate increasingly complex problems. People first needed to count sheep, then to owe money, then to divide land, then to measure the diagonal of a square, and finally to describe waves. Each new need forced mathematicians to enlarge the idea of “number”. Numbers are more than symbols; they are representations of value and quantity, which AI systems must understand and manipulate.

### Natural numbers and whole numbers

We start with the **natural numbers**
``` math
\mathbb{N} = \{1, 2, 3, \dots\},
```
which are used for basic counting. (Some authors include $`0`$ in $`\mathbb{N}`$; in this book we do not.) Including zero gives the **whole numbers** $`\{0, 1, 2, 3, \dots\}`$. For example, if a robot counts objects on a table, it may report that there are $`5`$ items, a natural number. If no items are present, it reports $`0`$, a whole number.

Natural numbers are everywhere in AI: the number of training examples, the number of layers in a network, the number of classes in a classification problem, and the index of every element in an array are all natural numbers or whole numbers.

### Integers

Adding the negatives of the natural numbers gives the **integers**
``` math
\mathbb{Z} = \{\dots, -3, -2, -1, 0, 1, 2, 3, \dots\}.
```
The letter $`\mathbb{Z}`$ comes from the German word *Zahlen* (“numbers”). Integers let us represent opposite quantities: profit and loss, ascending and descending, forward and backward. A robot navigating a grid might use negative integers to indicate backward movement. For instance, moving $`-3`$ steps along the $`x`$-axis could represent moving three cells to the left.

### Rational numbers

**Rational numbers** are those that can be expressed as a ratio of two integers:
``` math
\mathbb{Q} = \left\{ \frac{p}{q} \;:\; p \in \mathbb{Z},\; q \in \mathbb{Z},\; q \neq 0 \right\}.
```
Examples are $`\frac{1}{2}`$, $`\frac{-3}{4}`$, and $`7 = \frac{7}{1}`$. Every rational number has a decimal expansion that either terminates (such as $`0.25`$) or repeats forever (such as $`0.333\ldots`$). Rational numbers are useful for exact ratios and for probabilities that are rational. For example, the probability of drawing a red card from a standard deck is exactly $`\frac{1}{2}`$.

### Irrational and real numbers

Not every quantity can be written as a fraction. Numbers such as $`\pi`$, $`e`$, and $`\sqrt{2}`$ are **irrational**: their decimal expansions never terminate and never repeat. Together, the rational and irrational numbers make up the **real numbers** $`\mathbb{R}`$, which we can picture as every point on an infinitely long line, the **number line** (Figure <a href="#fig:numberline" data-reference-type="ref" data-reference="fig:numberline">1.1</a>).

<figure id="fig:numberline" data-latex-placement="H">
<p>*[Figure omitted in the Markdown version; see the PDF.]*</p>
<figcaption>The real number line. Blue points are rational, red points are irrational.</figcaption>
</figure>

The real numbers have a crucial property called **completeness**: the line has no gaps. This is what makes calculus possible, and calculus is the engine behind the training of almost every modern machine-learning model.

An important and surprising fact is that the rational numbers, although they are *dense* (between any two real numbers there is a rational number), are still “fewer” than the real numbers in a precise sense. The sets $`\mathbb{N}`$, $`\mathbb{Z}`$, and $`\mathbb{Q}`$ are **countable**: their elements can be listed one after another in a sequence. The set $`\mathbb{R}`$ is **uncountable**: no such list exists. This distinction, discovered by Georg Cantor, explains why a computer, which can only hold a finite list of digits, can never represent most real numbers exactly.

> **Example: $`\sqrt{2}`$ is irrational** Suppose, for contradiction, that $`\sqrt{2} = \frac{p}{q}`$ where $`p`$ and $`q`$ are integers with no common factor. Squaring gives $`p^2 = 2q^2`$, so $`p^2`$ is even, and therefore $`p`$ is even; write $`p = 2k`$. Then $`4k^2 = 2q^2`$, so $`q^2 = 2k^2`$, and $`q`$ is also even. But then $`p`$ and $`q`$ share the factor $`2`$, contradicting our assumption. Hence $`\sqrt{2}`$ cannot be rational.

### Complex numbers

Finally, we have the **complex numbers** $`\mathbb{C}`$. A complex number has the form
``` math
z = a + bi, \qquad a, b \in \mathbb{R}, \qquad i^2 = -1,
```
where $`a`$ is the *real part* and $`b`$ the *imaginary part*. We can picture $`z`$ as the point $`(a,b)`$ in a plane. The **modulus** (length) of $`z`$ is $`|z| = \sqrt{a^2 + b^2}`$. For $`z = 2 + 3i`$ we get $`|z| = \sqrt{13} \approx 3.61`$.

A beautiful formula due to Euler connects complex numbers with trigonometry:
``` math
e^{i\theta} = \cos\theta + i\sin\theta.
```
This is why complex numbers are the natural language of waves and rotations. In AI they appear in signal processing (for example, the Fourier transform used to analyze audio) and in some neural-network architectures. A complex number such as $`z = 2 + 3i`$ might model a phase-shifted signal: its modulus gives the amplitude and its angle gives the phase.

### Summary of the number systems

The number systems are nested: each one contains the previous one. We write
``` math
\mathbb{N} \subset \mathbb{Z} \subset \mathbb{Q} \subset \mathbb{R} \subset \mathbb{C}.
```
Table <a href="#tab:numbers" data-reference-type="ref" data-reference="tab:numbers">1.1</a> summarizes them.

<div id="tab:numbers">

| **Symbol** | **Name** | **Examples** | **Typical use in AI** |
|:---|:---|:---|:---|
| $`\mathbb{N}`$ | Natural numbers | $`1, 2, 3`$ | counts, indices, class IDs |
| $`\mathbb{Z}`$ | Integers | $`-5, 0, 7`$ | pixel values, grid moves |
| $`\mathbb{Q}`$ | Rational numbers | $`\frac{1}{2}, -\frac{3}{4}`$ | exact probabilities, ratios |
| $`\mathbb{R}`$ | Real numbers | $`\pi, \sqrt{2}, 0.37`$ | weights, features, losses |
| $`\mathbb{C}`$ | Complex numbers | $`2 + 3i`$ | signals, Fourier methods |

The main number systems and where they appear in AI.

</div>

### Useful notation: absolute value, intervals, and sums

Three pieces of notation will appear throughout the book. The **absolute value** $`|x|`$ is the distance of $`x`$ from zero: $`|{-3}| = 3`$ and $`|3| = 3`$. An **interval** is a connected piece of the number line: $`[a,b]`$ means all $`x`$ with $`a \le x \le b`$ (endpoints included), while $`(a,b)`$ excludes the endpoints. For instance, the probability of any event lies in $`[0,1]`$.

The **summation symbol** $`\sum`$ abbreviates long sums:
``` math
\sum_{i=1}^{n} x_i = x_1 + x_2 + \cdots + x_n.
```
The average (mean) of $`n`$ numbers is then $`\bar{x} = \frac{1}{n}\sum_{i=1}^{n} x_i`$. Likewise $`\prod`$ denotes a product, and $`n! = n(n-1)\cdots 2\cdot 1`$ is the **factorial**, which counts the ways of arranging $`n`$ distinct objects.

### How computers store numbers

Mathematics lives in the world of ideal numbers; computers live in the world of finite memory. This gap is the source of many subtle bugs in AI software.

##### Integers.

A computer stores integers using a fixed number of bits. An unsigned 8-bit integer can represent the $`2^8 = 256`$ values $`0, 1, \dots, 255`$; this is exactly the range of pixel intensities in a standard grayscale image. A signed 32-bit integer represents values from $`-2^{31}`$ to $`2^{31} - 1`$, roughly $`\pm 2.1`$ billion. If a calculation exceeds this range, *overflow* occurs and the result silently wraps around to a wrong value.

##### Real numbers.

Because $`\mathbb{R}`$ is uncountable, a computer can only store a finite subset of it, called **floating-point numbers**. A 32-bit float (`float32`) carries about 7 significant decimal digits; a 64-bit float (`float64`) carries about 15 to 16. The spacing near $`1`$ is described by the format’s precision; the commonly quoted machine epsilon is about $`1.19 \times 10^{-7}`$ for `float32` and $`2.22 \times 10^{-16}`$ for `float64`.

One consequence is that even simple decimal fractions are only approximated. In Python,

<div class="center">

`0.1 + 0.2 == 0.3` evaluates to `False`,

</div>

because `0.1 + 0.2` is stored as $`0.30000000000000004`$. A practical rule is therefore to *never compare floating-point numbers with exact equality*; instead, test whether $`|a - b|`$ is smaller than a small tolerance.

> **AI Connection: Precision and deep learning**
>
> Training large neural networks in `float64` would be slow and memory-hungry, so practitioners often use `float32`, or even 16-bit formats, trading some precision for speed and memory. This works because networks are surprisingly tolerant of small numerical errors, but it can fail: when many tiny numbers are multiplied (as when multiplying many probabilities) the result may *underflow* to $`0`$. A standard remedy, used throughout machine learning, is to work with logarithms and add instead of multiplying. Floating-point formats also have a range of subnormal values below the smallest positive normal value; values smaller than the representable range may underflow to zero.

> **Common Pitfall: Confusing the ideal with the stored number**
>
> Do not assume that code which is correct on paper is correct in floating-point arithmetic. Subtracting two nearly equal numbers, dividing by a tiny number, or adding a very small number to a very large one can all destroy accuracy.

## Sets and Set Notation

A **set** is a well-defined collection of distinct elements. Sets are fundamental in mathematics and computer science because they offer a way to group data. They are denoted by curly braces. For example, the set $`A = \{2, 4, 6\}`$ contains three even numbers. We write $`2 \in A`$ to say “$`2`$ is an element of $`A`$” and $`5 \notin A`$ to say “$`5`$ is not an element of $`A`$”. Two properties make sets special: the order of elements does not matter, so $`\{2, 4, 6\} = \{6, 4, 2\}`$, and repetition is ignored, so $`\{2, 2, 4, 6\} = \{2, 4, 6\}`$.

### Ways of describing a set

A finite set can be described by **listing** its elements, as above. Larger or infinite sets are described using **set-builder notation**:
``` math
E = \{ n \in \mathbb{Z} : n \text{ is even} \}.
```
This is read “the set of all integers $`n`$ such that $`n`$ is even”. Another example is the unit interval $`\{x \in \mathbb{R} : 0 \le x \le 1\} = [0,1]`$. The set with no elements is the **empty set**, written $`\emptyset`$ or $`\{\}`$.

### Cardinality and subsets

The number of elements of a finite set $`A`$ is its **cardinality**, written $`|A|`$. For $`A = \{2,4,6\}`$ we have $`|A| = 3`$, and $`|\emptyset| = 0`$.

> **Definition: Subset**
>
> A set $`A`$ is a **subset** of $`B`$, written $`A \subseteq B`$, if every element of $`A`$ is also an element of $`B`$. If in addition $`A \neq B`$, we write $`A \subset B`$ and call $`A`$ a *proper* subset. Two sets are equal exactly when $`A \subseteq B`$ and $`B \subseteq A`$.

For every set $`A`$ we have $`\emptyset \subseteq A`$ and $`A \subseteq A`$. In many problems there is a **universal set** $`U`$ that contains everything under discussion, for instance the set of all emails in a dataset.

### Set operations

Let $`A = \{1, 2\}`$ and $`B = \{2, 3\}`$.

- The **union** $`A \cup B`$ combines all unique elements from both sets: $`A \cup B = \{1, 2, 3\}`$.

- The **intersection** $`A \cap B`$ includes only elements common to both sets: $`A \cap B = \{2\}`$.

- The **set difference** $`A - B`$ (also written $`A \setminus B`$) includes elements in $`A`$ that are not in $`B`$: $`A - B = \{1\}`$.

- The **complement** $`A^{c}`$ contains the elements of the universal set $`U`$ that are not in $`A`$.

Two sets are **disjoint** if $`A \cap B = \emptyset`$. These operations can be pictured with **Venn diagrams**, as in Figure <a href="#fig:venn" data-reference-type="ref" data-reference="fig:venn">1.2</a>.

<figure id="fig:venn" data-latex-placement="H">
<p>*[Figure omitted in the Markdown version; see the PDF.]*</p>
<figcaption>Venn diagrams of the union, intersection, and difference of two sets. The shaded region is the result.</figcaption>
</figure>

##### Useful laws.

Set operations obey rules reminiscent of ordinary algebra. For any sets $`A`$, $`B`$, $`C`$:
``` math
\begin{align*}
A \cup B &= B \cup A, & A \cap B &= B \cap A && \text{(commutativity)}\\
A \cap (B \cup C) &= (A \cap B) \cup (A \cap C) && && \text{(distributivity)}\\
(A \cup B)^c &= A^c \cap B^c, & (A \cap B)^c &= A^c \cup B^c && \text{(De Morgan's laws)}.
\end{align*}
```
Finally, the **inclusion–exclusion principle** tells us how to count a union without counting the overlap twice:
``` math
|A \cup B| = |A| + |B| - |A \cap B|.
```

> **Example: Counting with inclusion–exclusion**
>
> In a dataset of $`100`$ customers, $`60`$ bought product $`X`$ and $`45`$ bought product $`Y`$, while $`20`$ bought both. How many bought at least one of the two? Here $`|X \cup Y| = 60 + 45 - 20 = 85`$. Consequently $`15`$ customers bought neither.

### Power sets and Cartesian products

The **power set** $`\mathcal{P}(A)`$ is the set of all subsets of $`A`$. For $`A = \{a, b\}`$,
``` math
\mathcal{P}(A) = \{\emptyset, \{a\}, \{b\}, \{a, b\}\}.
```
If $`|A| = n`$ then $`|\mathcal{P}(A)| = 2^n`$, because each of the $`n`$ elements is independently either in or out of a subset.

> **AI Connection: Feature selection and combinatorial explosion**
>
> Suppose a dataset has $`20`$ candidate features and we want to find the best subset of features for a model. The number of possible subsets is $`2^{20} = 1{,}048{,}576`$; for $`40`$ features it exceeds a trillion. This exponential growth is why exhaustive search is infeasible and why practical feature-selection methods rely on heuristics.

The **Cartesian product** of two sets is the set of all ordered pairs:
``` math
A \times B = \{(a, b) : a \in A,\; b \in B\}.
```
If $`A = \{1, 2\}`$ and $`B = \{x, y\}`$ then $`A \times B = \{(1,x), (1,y), (2,x), (2,y)\}`$ and $`|A \times B| = |A|\cdot|B|`$. The most important example is $`\mathbb{R}^2 = \mathbb{R} \times \mathbb{R}`$, the plane, and more generally $`\mathbb{R}^n`$, the set of all lists of $`n`$ real numbers. In machine learning, a data point with $`n`$ measured features is an element of $`\mathbb{R}^n`$, and the set $`\mathbb{R}^n`$ is called the **feature space**.

### Relations and functions

A **relation** between sets $`A`$ and $`B`$ is any subset of $`A \times B`$. A **function** $`f: A \to B`$ is a relation in which each element $`a \in A`$ is paired with *exactly one* element $`f(a) \in B`$. The set $`A`$ is the **domain**, $`B`$ is the **codomain**, and the set of values actually produced, $`\{f(a) : a \in A\}`$, is the **range**.

A function is **injective** (one-to-one) if different inputs give different outputs, and **surjective** (onto) if every element of the codomain is produced. It is **bijective** if it is both; in that case an inverse function exists.

> **AI Connection: A model is a function**
>
> A trained classifier is a function $`f: \mathbb{R}^n \to L`$ from feature space to a finite label set, for example $`L = \{\text{cat}, \text{dog}, \text{bird}\}`$. A regression model is a function $`f: \mathbb{R}^n \to \mathbb{R}`$. A neural-network layer is a function $`\mathbb{R}^m \to \mathbb{R}^k`$. Thinking of models as functions between sets makes it easy to see how components fit together: the output set of one function must match the input set of the next.

A function that appears constantly in AI is the **sigmoid**
``` math
\sigma(x) = \frac{1}{1 + e^{-x}},
```
a function $`\sigma : \mathbb{R} \to (0,1)`$ that maps every real input to a value strictly between $`0`$ and $`1`$ (Figure <a href="#fig:sigmoid" data-reference-type="ref" data-reference="fig:sigmoid">1.3</a>). In binary classification, this output is often interpreted as an estimated probability; however, a sigmoid output is not automatically a well-calibrated probability.

<figure id="fig:sigmoid" data-latex-placement="H">
<p>*[Figure omitted in the Markdown version; see the PDF.]*</p>
<figcaption>The sigmoid function maps all real numbers into the interval <span class="math inline">(0, 1)</span>.</figcaption>
</figure>

### Sets in practice: similarity between sets

How similar are two users’ tastes, two documents, or two sets of tags? A simple and widely used measure is the **Jaccard similarity**:
``` math
J(A, B) = \frac{|A \cap B|}{|A \cup B|}.
```
It equals $`0`$ when the sets are disjoint and $`1`$ when they are identical.

> **Example: Movie genres**
>
> Alice likes the genres $`A = \{\text{action}, \text{comedy}, \text{drama}\}`$ and Bob likes $`B = \{\text{comedy}, \text{drama}, \text{thriller}, \text{romance}\}`$. Then $`A \cap B = \{\text{comedy}, \text{drama}\}`$ has $`2`$ elements, and $`A \cup B`$ has $`5`$ elements. So
> ``` math
> J(A,B) = \frac{2}{5} = 0.4.
> ```
> A recommender system might use such values to find users with similar tastes.

## Logic and Propositions

**Logic** provides the rules for reasoning. It allows us to build models that can simulate decision-making and learning. A **proposition** is a statement that is either true or false, but not both. For example, “It is raining” is a proposition—it can be verified as true or false. “$`2 + 2 = 5`$” is also a proposition (a false one). By contrast, “Close the door!” and “What time is it?” are not propositions, and neither is “$`x > 3`$” until a value for $`x`$ is given.

### Logical connectives

Logical operations, called **connectives**, are used to combine propositions into more complex ones.

- The **AND** ($`\land`$) operator (conjunction) returns true if both statements are true.

- The **OR** ($`\lor`$) operator (disjunction) is true if at least one statement is true. Note that this is the *inclusive* “or”.

- The **NOT** ($`\lnot`$) operator (negation) inverts a truth value.

- The **XOR** ($`\oplus`$) operator (exclusive or) is true if exactly one statement is true.

For instance, if $`p`$: “The input is valid” and $`q`$: “The output is correct”, then $`p \land q`$ is true only if both the input and output meet the criteria.

### Truth tables

We can evaluate these logical relationships using **truth tables**, which list the value of a compound statement for every combination of truth values of its parts. Writing $`T`$ for true and $`F`$ for false:

<div id="tab:truth">

| $`p`$ | $`q`$ | $`p \land q`$ | $`p \lor q`$ | $`p \oplus q`$ | $`\lnot p`$ |
|:-----:|:-----:|:-------------:|:------------:|:--------------:|:-----------:|
|   T   |   T   |       T       |      T       |       F        |      F      |
|   T   |   F   |       F       |      T       |       T        |      F      |
|   F   |   T   |       F       |      T       |       T        |      T      |
|   F   |   F   |       F       |      F       |       F        |      T      |

Truth table for the basic connectives.

</div>

A table for $`n`$ propositions has $`2^n`$ rows, which again shows how quickly combinatorial possibilities grow.

### Implication and related statements

More complex logic involves **implication** ($`p \Rightarrow q`$), which reads as “if $`p`$, then $`q`$”. This is used in rule-based systems. For example, in a medical diagnostic AI, a rule might be: “If the temperature is above $`38^\circ`$C, then the patient has a fever.” This form of logical structure helps encode knowledge into AI programs.

<div id="tab:implication">

| $`p`$ | $`q`$ | $`p \Rightarrow q`$ | $`p \Leftrightarrow q`$ |
|:-----:|:-----:|:-------------------:|:-----------------------:|
|   T   |   T   |          T          |            T            |
|   T   |   F   |          F          |            F            |
|   F   |   T   |          T          |            F            |
|   F   |   F   |          T          |            T            |

Implication and equivalence. An implication is false only when $`p`$ is true and $`q`$ is false.

</div>

The truth table shows that $`p \Rightarrow q`$ is false only when $`p`$ is true and $`q`$ is false. Beginners are often puzzled that an implication with a false premise is true. Think of a promise: “If you pass the exam, I will buy you a gift.” The promise is broken only if you pass and receive no gift; if you fail, the promise has not been violated whatever happens.

From an implication $`p \Rightarrow q`$ we can form three related statements:

- the **converse**: $`q \Rightarrow p`$;

- the **inverse**: $`\lnot p \Rightarrow \lnot q`$;

- the **contrapositive**: $`\lnot q \Rightarrow \lnot p`$.

The contrapositive is *logically equivalent* to the original implication, while the converse and inverse are not.

> **Common Pitfall: Confusing an implication with its converse**
>
> “If it rains, the ground is wet” does not mean “if the ground is wet, it rained” (a sprinkler could be responsible). The same error occurs in data analysis when one assumes that because “all spam emails contain the word *free*”, every email containing *free* is spam.

### Logical equivalence and De Morgan’s laws

Two statements are **logically equivalent** ($`\equiv`$) if they have the same truth value in every case. A statement that is always true is a **tautology**, such as $`p \lor \lnot p`$, and one that is always false is a **contradiction**, such as $`p \land \lnot p`$. Some key equivalences are:
``` math
\begin{align*}
p \Rightarrow q &\equiv \lnot p \lor q, \\
p \Rightarrow q &\equiv \lnot q \Rightarrow \lnot p, \\
\lnot(p \land q) &\equiv \lnot p \lor \lnot q, \\
\lnot(p \lor q) &\equiv \lnot p \land \lnot q.
\end{align*}
```
The last two are **De Morgan’s laws**, which mirror the set-theoretic laws seen earlier. This is no coincidence: union corresponds to OR, intersection to AND, and complement to NOT. Indeed, $`x \in A \cap B`$ means $`(x \in A) \land (x \in B)`$.

> **Example: Negating a rule**
>
> The rule “the email is spam if it contains a link *and* comes from an unknown sender” is $`p \land q`$. Its negation, by De Morgan, is “the email has no link *or* comes from a known sender”, which is $`\lnot p \lor \lnot q`$.

### Predicates and quantifiers

Statements such as “$`x > 3`$” become propositions once $`x`$ is given a value. Such a statement $`P(x)`$ is called a **predicate**. Two quantifiers let us make statements about whole sets:

- the **universal quantifier** $`\forall`$ (“for all”), as in $`\forall x \in S,\ P(x)`$;

- the **existential quantifier** $`\exists`$ (“there exists”), as in $`\exists x \in S,\ P(x)`$.

For example, “every training example has a label from $`L`$” is written $`\forall x \in D,\ \text{label}(x) \in L`$, and “at least one email in the inbox is spam” is $`\exists e \in \text{Inbox},\ \text{spam}(e)`$.

Negation swaps the quantifiers:
``` math
\lnot \bigl(\forall x\ P(x)\bigr) \equiv \exists x\ \lnot P(x), \qquad
\lnot \bigl(\exists x\ P(x)\bigr) \equiv \forall x\ \lnot P(x).
```
To disprove “all swans are white” we need only one black swan. This is exactly the logic of a **counterexample**, and it is how many claims about algorithms are refuted.

### A glimpse of proof

A mathematical **proof** is a chain of logical steps showing that a statement follows from accepted facts. Three common techniques are:

1.  **Direct proof**: assume $`p`$ and derive $`q`$ step by step.

2.  **Proof by contrapositive**: prove $`\lnot q \Rightarrow \lnot p`$ instead.

3.  **Proof by contradiction**: assume the statement is false and derive an impossibility, as we did for $`\sqrt{2}`$.

A fourth technique, **mathematical induction**, proves a statement for all natural numbers by showing it holds for $`n = 1`$ and that its truth for $`n`$ implies its truth for $`n + 1`$. You will meet proofs when reading research papers on learning theory, where guarantees such as “this algorithm converges” require them.

### From logic to circuits and neurons

Logic is not merely a language; it is also hardware. Digital circuits are built from **logic gates** that compute AND, OR, and NOT on bits ($`1`$ for true, $`0`$ for false). Every computer program, and hence every AI system, ultimately runs on such gates.

Remarkably, a single artificial neuron can reproduce some of these gates. Consider a neuron with inputs $`x_1, x_2 \in \{0,1\}`$, weights $`w_1 = w_2 = 1`$, and a bias $`b`$. It outputs
``` math
y = \begin{cases} 1 & \text{if } x_1 + x_2 + b > 0, \\ 0 & \text{otherwise.} \end{cases}
```
With $`b = -1.5`$ the neuron outputs $`1`$ only when both inputs are $`1`$, so it computes $`x_1 \land x_2`$. With $`b = -0.5`$ it outputs $`1`$ when at least one input is $`1`$, so it computes $`x_1 \lor x_2`$.

> **AI Connection: The XOR problem**
>
> No choice of weights and bias lets a single neuron compute XOR. Geometrically, a single neuron separates the plane with a straight line, and the points $`(0,1)`$ and $`(1,0)`$ (where XOR is true) cannot be separated from $`(0,0)`$ and $`(1,1)`$ (where it is false) by any single line. This limitation, famously pointed out by Minsky and Papert in 1969, was overcome by stacking neurons in layers. Thus logic motivates one of the central ideas of deep learning: depth.

## Applications in AI

These basic mathematical tools play important roles across the AI landscape. This section collects several concrete examples that tie the chapter together.

### Numbers: preprocessing and encoding

**Numbers** are the backbone of all computations. For instance, when normalizing image pixel values, we transform raw integers ($`0`$–$`255`$) into real numbers between $`0`$ and $`1`$ by dividing by $`255`$. A pixel of intensity $`102`$ becomes $`102/255 = 0.4`$. Normalization keeps all inputs on a comparable scale, which helps training algorithms to converge.

More generally, features measured in different units (a person’s height in centimeters and income in dollars) are often **standardized**, using
``` math
z = \frac{x - \bar{x}}{s},
```
where $`\bar{x}`$ is the mean and $`s`$ the standard deviation. This will be developed in the statistics chapters.

### Sets: labels, classification, and one-hot encoding

**Sets** are used in machine learning for tasks like classification, where a model assigns a data point to one of several predefined categories. In a classification task, the set of possible labels could be $`L = \{\text{cat}, \text{dog}, \text{bird}\}`$, and each data point is assigned a label from this set.

Since algorithms work with numbers, categories are commonly converted by **one-hot encoding**, which maps each label to a vector in $`\{0,1\}^{|L|}`$ with a single $`1`$:
``` math
\text{cat} \mapsto (1,0,0), \qquad \text{dog} \mapsto (0,1,0), \qquad \text{bird} \mapsto (0,0,1).
```
This is a bijection between the label set and a set of standard vectors, and it avoids implying a false ordering such as “cat $`<`$ dog $`<`$ bird”.

### Sets: evaluating a classifier

Sets also give a clean way to define evaluation metrics. Let $`P`$ be the set of items a model predicted to be positive (say, flagged as spam), and $`R`$ the set of items that are truly positive. Then
``` math
\text{precision} = \frac{|P \cap R|}{|P|}, \qquad \text{recall} = \frac{|P \cap R|}{|R|}.
```
Precision answers “of the emails we flagged, what fraction were really spam?”, while recall answers “of the real spam, what fraction did we catch?”.

> **Example: Spam filter evaluation**
>
> A filter flags $`|P| = 8`$ emails. There are $`|R| = 10`$ spam emails in total, and $`|P \cap R| = 6`$ of the flagged emails are truly spam. Then precision $`= 6/8 = 0.75`$ and recall $`= 6/10 = 0.6`$. The filter is fairly trustworthy when it raises an alarm but misses $`40\%`$ of the spam.

### Logic: rules, keywords, and spam detection

Consider a spam detection system. The system may have a set of known spam keywords $`K = \{\text{free}, \text{win}, \text{prize}\}`$. If an incoming email contains any element from $`K`$, it may be flagged. The logic behind this can be represented as: “If the subject contains a keyword from $`K`$, then mark as spam.” In symbols, with $`W(e)`$ the set of words in the subject of email $`e`$:
``` math
W(e) \cap K \neq \emptyset \;\Rightarrow\; \text{spam}(e).
```
Here sets, logic, and a function (the spam indicator) work together in a single line.

### Logic: decision trees and expert systems

Another example is in decision trees, which rely on logical propositions to split data. Each node in the tree uses a proposition, like “Is income $`>`$ \$50,000?” to determine which branch to follow. Sets define the possible outcomes, and numbers are used to make the comparisons. Figure <a href="#fig:tree" data-reference-type="ref" data-reference="fig:tree">1.4</a> shows a deliberately simplified, illustrative loan-approval tree; it is not intended as a realistic lending policy.

<figure id="fig:tree" data-latex-placement="H">
<p>*[Figure omitted in the Markdown version; see the PDF.]*</p>
<figcaption>A small decision tree. Each internal node is a logical proposition; each path from the root to a leaf is a conjunction of propositions.</figcaption>
</figure>

Each path from root to leaf can be read as an “if–then” rule. The path to the leftmost leaf says: $`(\text{income} \le 50{,}000) \land (\lnot\,\text{debt}) \Rightarrow \text{Approve}`$. Thus a decision tree is nothing but a set of logical rules organized as a tree. Before modern machine learning, **expert systems** encoded human knowledge as large collections of such rules, and they remain valuable where decisions must be explainable, as in medicine and law.

### Putting it together

These examples show that numbers, sets, and logic are not abstract concepts—they are tools actively shaping the decision-making and learning capabilities of AI models. Table <a href="#tab:concepts" data-reference-type="ref" data-reference="tab:concepts">1.4</a> gathers the concepts of this chapter and their uses.

<div id="tab:concepts">

| **Concept** | **Mathematical idea** | **Where it appears in AI** |
|:---|:---|:---|
| Real numbers | $`\mathbb{R}`$, intervals | weights, features, loss values |
| Floating point | finite approximation of $`\mathbb{R}`$ | precision, underflow, overflow |
| Sets | union, intersection, $`|A|`$ | labels, vocabularies, evaluation metrics |
| Cartesian product | $`\mathbb{R}^n`$ | feature spaces, data points |
| Functions | $`f:A \to B`$ | models, activations, layers |
| Propositions | truth values, connectives | rules, filters, decision trees |
| Quantifiers | $`\forall`$, $`\exists`$ | specifications, counterexamples |

Concepts of Chapter 1 and their roles in AI.

</div>

## Code Lab: Numbers, Sets, and Logic in Python

This lab turns the ideas of the chapter into running code. You need Python 3.10 or newer and NumPy. The complete script and a Jupyter notebook are in the companion repository, in `notebooks/part1_foundations/`. Type the examples yourself, change them, and try to predict each output before you run the code.

### Lab 1: Numbers and floating-point arithmetic

We start with the surprising behaviour of decimal fractions and compare three ways of handling it.

    import math
    import numpy as np
    from fractions import Fraction

    print(0.1 + 0.2)                      # 0.30000000000000004
    print(0.1 + 0.2 == 0.3)               # False
    print(math.isclose(0.1 + 0.2, 0.3))   # True: compare with a tolerance
    print(Fraction(1, 10) + Fraction(2, 10) == Fraction(3, 10))  # True: exact

    for dt in (np.float16, np.float32, np.float64):
        print(dt.__name__, np.finfo(dt).eps)
    # float16 0.000977 | float32 1.1920929e-07 | float64 2.220446049250313e-16

The `Fraction` type stores rational numbers exactly, which is why the comparison succeeds, but it is far slower than floating point and is not used for large-scale numerical work. Next we examine integer overflow and the effect of very different magnitudes.

    print(np.array([255], dtype=np.uint8) + np.uint8(1))        # [0]
    print(np.array([2**31 - 1], dtype=np.int32) + np.int32(1))  # [-2147483648]
    print(2**100)       # Python integers never overflow
    print((1e16 + 1) - 1e16)    # 0.0 : the +1 is lost

    print(math.prod([0.1] * 1000))                             # 0.0 (underflow)
    print(round(sum(math.log(0.1) for _ in range(1000)), 2))   # -2302.59

> **AI Connection: What the lab shows**
>
> Fixed-width NumPy integers wrap around silently, whereas plain Python integers grow without limit. Multiplying a thousand probabilities underflows to $`0`$, while adding their logarithms gives a perfectly usable number. This is the reason machine-learning code works with log-probabilities.

### Lab 2: Sets

Python’s built-in `set` type mirrors the mathematical operations of this chapter.

    import itertools

    A, B = {1, 2, 3, 4}, {3, 4, 5}
    U = set(range(1, 7))
    print(A | B, A & B, A - B, B - A, U - A)
    # {1, 2, 3, 4, 5} {3, 4} {1, 2} {5} {5, 6}
    print(U - (A | B) == (U - A) & (U - B))     # True: De Morgan's law

    def jaccard(a, b):
        a, b = set(a), set(b)
        return len(a & b) / len(a | b) if (a | b) else 1.0

    alice = {"action", "comedy", "drama"}
    bob = {"comedy", "drama", "thriller", "romance"}
    print(jaccard(alice, bob))                  # 0.4

    def power_set(s):
        s = list(s)
        return [set(c) for r in range(len(s) + 1)
                for c in itertools.combinations(s, r)]

    print(len(power_set({"a", "b", "c"})))      # 8 = 2**3
    print(list(itertools.product([1, 2, 3], ["a", "b"])))   # Cartesian product

Note that the empty set is written `set()` in Python, because `{}` creates an empty dictionary. Try generating `power_set(range(25))` and watch how quickly memory fills up: this is the combinatorial explosion of feature subsets from Section 1.3.

### Lab 3: Logic and a single neuron

Truth tables can be generated automatically, and a brute-force search can confirm that no single neuron computes XOR.

    print("p q | and or xor implies")
    for p, q in itertools.product([True, False], repeat=2):
        print(int(p), int(q), "|", int(p and q), int(p or q),
              int(p != q), int((not p) or q))

    def neuron(x, w, b):
        return int(np.dot(w, x) + b > 0)

    inputs = list(itertools.product([0, 1], repeat=2))
    print([neuron(x, (1, 1), -1.5) for x in inputs])   # AND: [0, 0, 0, 1]
    print([neuron(x, (1, 1), -0.5) for x in inputs])   # OR:  [0, 1, 1, 1]

    # Search a grid of weights and biases for XOR = [0, 1, 1, 0]
    grid = np.linspace(-3, 3, 61)
    found = [(w1, w2, b) for w1 in grid for w2 in grid for b in grid
             if [neuron(x, (w1, w2), b) for x in inputs] == [0, 1, 1, 0]]
    print(len(found))      # 0 : no solution exists

An empty search result is evidence, not proof. The proof is geometric: a single neuron separates the plane with one straight line, and no line separates the XOR points. The search simply makes the limitation visible.

### Lab 4: Preprocessing and evaluation

Finally we connect the chapter to everyday AI tasks: normalization, one-hot encoding, and precision and recall defined with sets.

    pixels = np.array([0, 51, 102, 255], dtype=np.uint8)
    print(pixels / 255)                     # [0.  0.2 0.4 1. ]

    labels = ["cat", "dog", "bird"]
    print(np.eye(len(labels), dtype=int))   # rows are the one-hot vectors

    P, R = set(range(8)), set(range(2, 12))   # flagged, truly positive
    print(len(P & R) / len(P), len(P & R) / len(R))   # precision 0.75, recall 0.6

### Lab exercises

1.  **(Basic)** Use `np.finfo` to print the largest and smallest positive normal `float32` values. What does `np.float32(3.4e38) * 10` return?

2.  **(Basic)** Write `is_subset(a, b)` without using the `<=` operator, and test it on the sets of Exercise 5.

3.  **(Applied)** Write `truth_table(f, n)` that prints the truth table of any Boolean function of $`n`$ arguments, then use it to confirm that $`p \Rightarrow q`$ and $`\lnot q \Rightarrow \lnot p`$ are equivalent.

4.  **(Applied)** Implement a **half adder** and then a **full adder** using only the operators `&`, `|`, and `^`. Chain eight full adders to add two 8-bit integers.

5.  **(Coding)** Write a function that returns precision and recall from two sets, handling the case of an empty prediction set without a `ZeroDivisionError`. Decide what the right value is and justify it.

6.  **(Challenge)** Find the smallest integer $`n`$ for which `float64` cannot represent $`n + 1`$ exactly. Explain your answer using the $`53`$-bit significand.

## Common Mistakes to Avoid

1.  **Using exact equality on floats.** Compare with a tolerance instead.

2.  **Forgetting that sets ignore order and repetition.** If you need to count duplicates or keep order, you need a list or a *multiset*, not a set.

3.  **Mixing up $`\subset`$ and $`\in`$.** The element $`2`$ is *in* $`\{1,2,3\}`$ ($`2 \in \{1,2,3\}`$), whereas $`\{2\}`$ is a *subset* of it.

4.  **Reading “or” as exclusive.** In logic, $`p \lor q`$ is true when both are true.

5.  **Assuming a converse.** Knowing $`p \Rightarrow q`$ tells you nothing certain about $`q \Rightarrow p`$.

6.  **Negating quantifiers incorrectly.** The negation of “all” is “at least one does not”, not “none”.

## Summary

In this chapter, we introduced the fundamental concepts of numbers, sets, and logic—core ideas that underpin much of mathematics and AI. Numbers help represent and manipulate data: the nested systems $`\mathbb{N} \subset \mathbb{Z} \subset \mathbb{Q} \subset \mathbb{R} \subset \mathbb{C}`$ provide ever richer tools, though computers can only approximate the reals with finite-precision floating-point numbers. Sets allow us to group and compare elements through union, intersection, difference, complement, and the Cartesian product, and they underlie functions, feature spaces, and evaluation metrics. Logic provides the structure for reasoning and decision-making through propositions, connectives, implications, and quantifiers, and it connects directly to circuits, rule-based systems, and decision trees.

These concepts are the starting point for everything from machine learning algorithms to database queries and intelligent agents. A strong foundation in these areas is essential for anyone pursuing a deeper understanding of AI.

The journey into AI mathematics continues with topics such as algebra, calculus, and probability—all of which build upon the ideas introduced here.

### Key terms

natural number, integer, rational, irrational, real, complex; floating point, machine epsilon; set, element, subset, universal set, empty set, cardinality; union, intersection, difference, complement; power set, Cartesian product; relation, function, domain, range; proposition, connective, truth table, implication, contrapositive, tautology; predicate, quantifier.

## Exercises

1.  Classify each number as natural, integer, rational, irrational, real, or complex (list all that apply): $`-7`$, $`\frac{22}{7}`$, $`\sqrt{9}`$, $`\sqrt{3}`$, $`3 - 4i`$.

2.  Compute the modulus of $`z = 3 - 4i`$.

3.  An unsigned 16-bit integer can store how many distinct values? What is the largest one?

4.  Explain why testing `x == 0.3` in code is risky when `x` results from floating-point calculations. What would you do instead?

5.  Let $`A = \{1,2,3,4\}`$, $`B = \{3,4,5\}`$ and universal set $`U = \{1,\dots,6\}`$. Compute $`A \cup B`$, $`A \cap B`$, $`A - B`$, $`B - A`$, and $`A^c`$.

6.  Verify De Morgan’s law $`(A \cup B)^c = A^c \cap B^c`$ for the sets in Exercise 5.

7.  In a survey of $`120`$ people, $`70`$ like tea, $`65`$ like coffee, and $`30`$ like both. How many like neither?

8.  List $`\mathcal{P}(\{a,b,c\})`$. How many elements does it have?

9.  If $`A = \{1,2,3\}`$ and $`B = \{a,b\}`$, list $`A \times B`$ and give $`|A \times B|`$.

10. Compute the Jaccard similarity of $`A = \{\text{red}, \text{green}, \text{blue}\}`$ and $`B = \{\text{green}, \text{blue}, \text{black}, \text{white}\}`$.

11. A model flags $`12`$ transactions as fraudulent. In truth there are $`15`$ fraudulent transactions and $`9`$ of the flagged ones are among them. Compute precision and recall.

12. Build the truth table of $`(p \lor q) \land \lnot(p \land q)`$. Which familiar connective is this?

13. Write the converse and the contrapositive of: “If a number is divisible by $`4`$, then it is even.” Which of them are true?

14. Use a truth table to show that $`p \Rightarrow q \equiv \lnot p \lor q`$.

15. Negate: “Every image in the dataset is at least $`224 \times 224`$ pixels.” Write both statements with quantifiers.

16. Find weights and a bias for a single neuron (with the step rule used in this chapter) that computes NOT $`x_1`$ for $`x_1 \in \{0,1\}`$.

17. **Challenge.** Prove that the sum of two even integers is even, and that $`\sqrt{3}`$ is irrational.

### Answers to selected exercises

1.  $`-7`$: integer, rational, real, complex. $`\frac{22}{7}`$: rational, real, complex. $`\sqrt{9} = 3`$: natural, integer, rational, real, complex. $`\sqrt{3}`$: irrational, real, complex. $`3-4i`$: complex only.

2.  $`|z| = \sqrt{9 + 16} = 5`$.

3.  $`2^{16} = 65{,}536`$ values; the largest is $`65{,}535`$.

4.  $`A \cup B = \{1,2,3,4,5\}`$, $`A \cap B = \{3,4\}`$, $`A - B = \{1,2\}`$, $`B - A = \{5\}`$, $`A^c = \{5,6\}`$.

5.  Both sides equal $`\{6\}`$.

6.  $`|T \cup C| = 70 + 65 - 30 = 105`$, so $`15`$ like neither.

7.  The power set has $`2^3 = 8`$ elements: $`\emptyset`$, $`\{a\}`$, $`\{b\}`$, $`\{c\}`$, $`\{a,b\}`$, $`\{a,c\}`$, $`\{b,c\}`$, $`\{a,b,c\}`$.

8.  $`|A \times B| = 6`$.

9.  $`J = 2/5 = 0.4`$.

10. Precision $`= 9/12 = 0.75`$; recall $`= 9/15 = 0.6`$.

11. The formula is true exactly when $`p`$ and $`q`$ differ, so it is XOR.

12. Converse: “if a number is even, then it is divisible by $`4`$” (false: $`6`$ is a counterexample). Contrapositive: “if a number is not even, then it is not divisible by $`4`$” (true).

13. $`\exists`$ image in the dataset with width $`< 224`$ or height $`< 224`$.

14. For example $`w_1 = -1`$, $`b = 0.5`$: the output is $`1`$ when $`-x_1 + 0.5 > 0`$, i.e. when $`x_1 = 0`$.

## References

- Goldberg, D. (1991). What every computer scientist should know about floating-point arithmetic. *ACM Computing Surveys, 23*(1), 5–48.

- Goodfellow, I., Bengio, Y., & Courville, A. (2016). *Deep learning*. MIT Press.

- Lay, D. C. (2012). *Linear algebra and its applications*. Pearson.

- Minsky, M., & Papert, S. (1969). *Perceptrons*. MIT Press.

- Rosen, K. H. (2018). *Discrete mathematics and its applications*. McGraw-Hill Education.

- Siadati, S. (2021). *Mathematical and statistical foundations of AI*. https://doi.org/10.5281/zenodo.15713364

- Stewart, J. (2015). *Precalculus: Mathematics for calculus*. Cengage Learning.

# Arithmetic and Order of Operations

## Introduction

In the previous chapter we met the number systems and saw that computers store them only approximately. In this chapter we put those numbers to work. **Arithmetic**—addition, subtraction, multiplication, division, powers, roots, and logarithms—is the language in which every formula in this book is written. A neural network, however large, is in the end an enormous expression built from these operations, and a computer evaluates it by following strict rules about *which operation to do first*.

Those rules are called the **order of operations**. They look trivial, yet they cause a surprising number of real bugs: a missing pair of parentheses silently changes a loss function, a sign error makes a model move *away* from the optimum, and a careless exponent turns a probability into nonsense.

### Why start here?

Every later chapter assumes that you can read and evaluate an expression without hesitation. Questions that confuse beginners in code are answered by the material below. Why does Python print $`-4`$ for `-2**2`? Why does `-7 % 3` equal $`2`$ and not $`-1`$? Why does adding a very small number to a very large one sometimes change nothing? Why can a softmax function return `nan`, and how does subtracting a single number fix it?

### What you will learn

By the end of this chapter you should be able to:

- perform the basic operations and state the algebraic laws they obey (commutative, associative, distributive);

- work with integer division, remainders, exponents, roots, and logarithms, and apply their rules;

- evaluate any expression correctly using the order of operations, and write expressions that are unambiguous;

- compute confidently with negative numbers, including signs in products, powers, and remainders;

- recognize where these ideas appear in AI: weighted sums, loss functions, activation functions, gradient updates, batching, numerical stability, and memory estimates.

### How to read this chapter

The layout is the same as before: definitions in blue boxes, worked examples in gray boxes, “AI Connection” boxes in green, and common pitfalls in red. Try to compute each example yourself before reading the solution. Exercises with answers are at the end of the chapter.

## Basic Arithmetic Operations

### The four operations

The four basic operations combine two numbers into one:

- **Addition** ($`a + b`$) combines quantities: the *sum*.

- **Subtraction** ($`a - b`$) finds the difference between quantities.

- **Multiplication** ($`a \times b`$, $`a \cdot b`$, or simply $`ab`$) is repeated addition: $`4 \times 3 = 3 + 3 + 3 + 3 = 12`$. The result is the *product*.

- **Division** ($`a \div b`$ or $`a/b`$) splits a quantity into equal parts; the result is the *quotient*.

Subtraction and division are not really new operations. Subtracting a number means adding its **opposite** (additive inverse), and dividing by a nonzero number means multiplying by its **reciprocal** (multiplicative inverse):
``` math
a - b = a + (-b), \qquad a \div b = a \cdot \frac{1}{b} \quad (b \neq 0).
```
This viewpoint will matter in the order-of-operations section, because it explains why $`8 - 3 + 2`$ must be read from left to right.

### Laws of arithmetic

Addition and multiplication of real numbers obey a small set of rules that we use constantly without noticing them.

> **Definition: Laws of arithmetic**
>
> For all real numbers $`a`$, $`b`$, $`c`$:
>
> - **Commutative:** $`a + b = b + a`$ and $`ab = ba`$.
>
> - **Associative:** $`(a + b) + c = a + (b + c)`$ and $`(ab)c = a(bc)`$.
>
> - **Distributive:** $`a(b + c) = ab + ac`$.
>
> - **Identity:** $`a + 0 = a`$ and $`a \cdot 1 = a`$.
>
> - **Inverse:** $`a + (-a) = 0`$, and $`a \cdot \frac{1}{a} = 1`$ when $`a \neq 0`$.

The distributive law lets us expand and factor. For instance $`7 \times 98 = 7 \times (100 - 2) = 700 - 14 = 686`$ is a quick mental calculation, and $`3x + 3y = 3(x + y)`$ is the same law read backwards.

Subtraction and division do *not* obey the commutative or associative laws:
``` math
\begin{align*}
5 - 3 &\neq 3 - 5, & (8 - 4) - 2 &= 2 \neq 6 = 8 - (4 - 2),\\
8 \div 2 &\neq 2 \div 8, & (8 \div 4) \div 2 &= 1 \neq 4 = 8 \div (4 \div 2).
\end{align*}
```

> **AI Connection: Laws that fail in floating point**
>
> The laws above hold for ideal real numbers, not for the finite-precision numbers of Chapter 1. In `float64`, $`(10^{16} + 1) - 10^{16}`$ evaluates to $`0`$, because $`10^{16} + 1`$ is rounded back to $`10^{16}`$, whereas $`(10^{16} - 10^{16}) + 1`$ evaluates to $`1`$. The same numbers, added in a different order, give different answers. This is why summing millions of numbers in a different order (for example on a GPU versus a CPU) can produce slightly different results.

### Division by zero

Division by zero is undefined, and the reason is worth knowing. Suppose $`\frac{a}{0} = c`$ for some number $`c`$. By the definition of division this would mean $`a = 0 \cdot c = 0`$. So if $`a \neq 0`$, no number $`c`$ can work. If $`a = 0`$, then every number $`c`$ works, and the answer is not unique. Either way, the expression has no sensible value.

Programming languages handle this in different ways. Python raises a `ZeroDivisionError` for `1/0.0`, whereas NumPy returns `inf` (and `0.0/0.0` gives `nan`, “not a number”) together with a warning. A `nan` that appears in a loss function will spread to every weight it touches, so it pays to understand where such values originate.

### Integer division and remainders

When we divide integers, we often want a whole-number quotient and what is left over. This is described by Euclid’s division theorem.

> **Definition: Quotient and remainder**
>
> For integers $`a`$ and $`b > 0`$ there are unique integers $`q`$ (the **quotient**) and $`r`$ (the **remainder**) such that
> ``` math
> a = bq + r, \qquad 0 \le r < b.
> ```
> In Python, $`q`$ is written `a // b` and $`r`$ is written `a % b` (the **modulo** operation).

> **Example: Dividing with a remainder**
>
> Divide $`17`$ by $`5`$. Since $`17 = 5 \times 3 + 2`$, the quotient is $`q = 3`$ and the remainder is $`r = 2`$. Thus `17 // 5` is $`3`$ and `17 % 5` is $`2`$. A remainder of $`0`$ means that $`b`$ divides $`a`$ exactly; this is how we test whether a number is even: $`n`$ is even if `n % 2 == 0`.

### Exponents and roots

Just as multiplication is repeated addition, an **exponent** is repeated multiplication: for a natural number $`n`$,
``` math
a^n = \underbrace{a \cdot a \cdots a}_{n \text{ factors}}.
```
The number $`a`$ is the *base* and $`n`$ is the *exponent* or *power*. We extend the definition so that the laws below keep working: $`a^0 = 1`$ for $`a \neq 0`$, negative exponents mean reciprocals, and fractional exponents mean roots.

> **Definition: Laws of exponents**
>
> For $`a, b > 0`$ and real numbers $`m, n`$:
> ``` math
> \begin{align*}
> a^m \cdot a^n &= a^{m+n}, & \frac{a^m}{a^n} &= a^{m-n}, & (a^m)^n &= a^{mn},\\
> (ab)^n &= a^n b^n, & a^{-n} &= \frac{1}{a^n}, & a^{1/n} &= \sqrt[n]{a}.
> \end{align*}
> ```

> **Example: Using the laws of exponents**
>
> \(a\) $`\dfrac{2^3 \cdot 2^4}{2^5} = 2^{3+4-5} = 2^2 = 4`$.\
> (b) $`8^{2/3} = \bigl(8^{1/3}\bigr)^2 = 2^2 = 4`$.\
> (c) $`16^{-1/2} = \dfrac{1}{16^{1/2}} = \dfrac{1}{4}`$.

Powers grow quickly, and the type of growth matters. Figure <a href="#fig:growth" data-reference-type="ref" data-reference="fig:growth">2.1</a> compares a linear function, a quadratic function, and an exponential function. Beyond $`x = 4`$ the exponential $`2^x`$ overtakes the quadratic $`x^2`$ and never looks back. This is the same explosive growth we saw for the number of feature subsets $`2^n`$ in Chapter 1.

<figure id="fig:growth" data-latex-placement="H">
<p>*[Figure omitted in the Markdown version; see the PDF.]*</p>
<figcaption>Linear, quadratic, and exponential growth. At <span class="math inline"><em>x</em> = 6</span> the three functions equal <span class="math inline">6</span>, <span class="math inline">36</span>, and <span class="math inline">64</span>.</figcaption>
</figure>

### Logarithms

A **logarithm** undoes an exponent. It answers the question: “to what power must the base be raised to give this number?”

> **Definition: Logarithm**
>
> For a base $`b > 0`$ with $`b \neq 1`$ and a number $`x > 0`$,
> ``` math
> \log_b x = y \quad \text{means} \quad b^y = x.
> ```
> The **natural logarithm** $`\ln x = \log_e x`$ uses the base $`e \approx 2.718`$. Common bases are $`10`$ (written $`\log_{10}`$) and $`2`$ (written $`\log_2`$).

For example $`\log_2 8 = 3`$ because $`2^3 = 8`$; $`\log_{10} 1000 = 3`$; and $`\log_2 \tfrac{1}{8} = -3`$. Logarithms turn multiplication into addition, which is the reason they are indispensable in machine learning:
``` math
\begin{align*}
\log_b(xy) &= \log_b x + \log_b y, & \log_b\!\left(\frac{x}{y}\right) &= \log_b x - \log_b y,\\
\log_b(x^k) &= k \log_b x, & \log_b(b^x) &= x.
\end{align*}
```
The logarithm is defined only for *positive* numbers: $`\ln 0`$ is undefined (it tends to $`-\infty`$), and so is the logarithm of a negative number.

### Scientific notation and estimation

Very large and very small numbers are written in **scientific notation**, $`m \times 10^k`$ with $`1 \le m < 10`$. For instance $`0.00042 = 4.2 \times 10^{-4}`$ and $`175{,}000{,}000{,}000 = 1.75 \times 10^{11}`$. Multiplying two such numbers means multiplying the $`m`$ parts and adding the exponents $`k`$.

Estimating with powers of ten is a valuable skill: it lets you check whether a result is plausible before you trust it. A handy fact is that $`2^{10} = 1024 \approx 10^3`$, so a kilobyte is about a thousand bytes and $`2^{20} \approx 10^6`$.

## Order of Operations

### The rules

An expression such as $`3 + 4 \times 2`$ has two possible readings: $`(3 + 4) \times 2 = 14`$ or $`3 + (4 \times 2) = 11`$. To make every expression mean exactly one thing, mathematicians agreed on a priority order, summarized in Figure <a href="#fig:order" data-reference-type="ref" data-reference="fig:order">2.2</a>.

<figure id="fig:order" data-latex-placement="H">
<p>*[Figure omitted in the Markdown version; see the PDF.]*</p>
<figcaption>The order of operations. Operations of equal priority are evaluated from left to right, except exponents, which are evaluated from right to left.</figcaption>
</figure>

In English-speaking countries this is often remembered as **PEMDAS** (Parentheses, Exponents, Multiplication and Division, Addition and Subtraction); in other places it appears as BODMAS or BEDMAS. The mnemonic has one well-known trap: multiplication does *not* come before division, and addition does *not* come before subtraction. Each pair has the same priority, and ties are broken by reading from left to right. This is justified by the view from Section 2.2: $`8 - 3 + 2`$ means $`8 + (-3) + 2`$, which equals $`7`$ no matter how we group the terms, whereas $`8 - (3 + 2) = 3`$ would be a different expression.

> **Example: Evaluating step by step**
>
> Evaluate $`3 + 4 \times 2 - 6 \div 3`$.
>
> Multiplication and division first: $`4 \times 2 = 8`$ and $`6 \div 3 = 2`$. Then, from left to right, $`3 + 8 - 2 = 9`$.

> **Example: Parentheses and exponents together**
>
> Evaluate $`2 + 3 \times (4 - 1)^2 \div 9`$.
>
> Parentheses: $`4 - 1 = 3`$. Exponent: $`3^2 = 9`$. Now we have $`2 + 3 \times 9 \div 9`$. Multiplication and division from left to right: $`3 \times 9 = 27`$, then $`27 \div 9 = 3`$. Finally $`2 + 3 = 5`$.

> **Example: Equal priority: left to right**
>
> Compute $`24 \div 4 \times 2`$. Reading from left to right, $`24 \div 4 = 6`$ and then $`6 \times 2 = 12`$. The result is $`12`$, *not* $`3`$. If we wanted to divide by the product $`4 \times 2`$ we would have to write $`24 \div (4 \times 2) = 3`$.

### Exponents: a special case

Exponents are evaluated from *right to left*. That means
``` math
2^{3^2} = 2^{(3^2)} = 2^9 = 512, \qquad \text{not} \qquad (2^3)^2 = 8^2 = 64.
```
A sign in front of a base is another classic trap. The exponent applies first, and the minus sign comes afterwards:
``` math
-3^2 = -(3^2) = -9, \qquad \text{while} \qquad (-3)^2 = 9.
```

> **Common Pitfall: Hidden ambiguity**
>
> Expressions such as $`8 \div 2(2+2)`$ are written differently by different authors and even by different calculators, because it is not clear whether the implied multiplication binds more tightly than the division. Under strict left-to-right evaluation the answer is $`16`$; if $`2(2+2)`$ is treated as one unit the answer is $`1`$. The lesson is not to memorize a winner but to *avoid writing ambiguous expressions*. When in doubt, add parentheses.

### Fraction bars and radicals

A fraction bar or a radical sign acts as a pair of invisible parentheses. In
``` math
\frac{3 + 5}{2 + 2} = \frac{8}{4} = 2,
```
the numerator and the denominator are each evaluated first. If we typed this on a calculator or in code, we would have to write `(3 + 5) / (2 + 2)`; typing `3 + 5 / 2 + 2` instead computes $`3 + 2.5 + 2 = 7.5`$. In the same way, $`\sqrt{9 + 16} = \sqrt{25} = 5`$ is not equal to $`\sqrt{9} + \sqrt{16} = 7`$.

### Order of operations in code

Programming languages follow nearly the same rules, but with their own notation. Table <a href="#tab:precedence" data-reference-type="ref" data-reference="tab:precedence">2.1</a> lists the order used by Python, from highest to lowest priority.

<div id="tab:precedence">

| **Priority** | **Operation** | **Python** | **Example** |
|:--:|:---|:---|:---|
| 1 | parentheses | `( )` | `(2 + 3) * 4` $`= 20`$ |
| 2 | exponent (right to left) | `**` | `2 ** 3 ** 2` $`= 512`$ |
| 3 | sign (unary minus) | `-x` | `-2 ** 2` $`= -4`$ |
| 4 | multiply, divide, floor-divide, remainder | `* / // %` | `7 // 2 * 2` $`= 6`$ |
| 5 | add, subtract | `+ -` | `1 + 2 * 3` $`= 7`$ |

Operator precedence in Python, from highest to lowest.

</div>

Note that the exponent sits above the unary minus, which is exactly why `-2 ** 2` gives $`-4`$, matching the mathematical rule for $`-2^2`$. Operators on the same row are evaluated from left to right, so `7 // 2 * 2` means `(7 // 2) * 2`.

## Working with Negative Numbers

### Opposites and the number line

Every number $`a`$ has an **opposite** $`-a`$ on the other side of zero, at the same distance from it. The opposite of $`5`$ is $`-5`$, the opposite of $`-5`$ is $`5`$, and so $`-(-a) = a`$. On the number line, adding a positive number moves to the right and adding a negative number moves to the left (Figure <a href="#fig:addneg" data-reference-type="ref" data-reference="fig:addneg">2.3</a>).

<figure id="fig:addneg" data-latex-placement="H">
<p>*[Figure omitted in the Markdown version; see the PDF.]*</p>
<figcaption>Computing <span class="math inline">3 + (−5) = −2</span> on the number line: start at <span class="math inline">3</span> and move five units to the left.</figcaption>
</figure>

### Adding and subtracting

To add two numbers with the same sign, add their absolute values and keep the sign: $`(-4) + (-3) = -7`$. For different signs, subtract the smaller absolute value from the larger and keep the sign of the number with the larger absolute value: $`9 + (-12) = -3`$. For subtraction, change it to addition of the opposite:
``` math
5 - (-3) = 5 + 3 = 8, \qquad -2 - 6 = -2 + (-6) = -8.
```

### Multiplying and dividing

The sign of a product or quotient follows a simple pattern, summarized in Table <a href="#tab:signs" data-reference-type="ref" data-reference="tab:signs">2.2</a>.

<div id="tab:signs">

| $`a`$ | $`b`$ | $`a \times b`$ **and** $`a \div b`$ |
|:-----:|:-----:|:-----------------------------------:|
| $`+`$ | $`+`$ |                $`+`$                |
| $`+`$ | $`-`$ |                $`-`$                |
| $`-`$ | $`+`$ |                $`-`$                |
| $`-`$ | $`-`$ |                $`+`$                |

Sign rules for multiplication and division: equal signs give $`+`$, different signs give $`-`$.

</div>

Why is a negative times a negative positive? It is forced by the distributive law. We know $`(-1)\cdot 1 = -1`$ and
``` math
(-1)(-1) + (-1)(1) = (-1)\bigl((-1) + 1\bigr) = (-1)\cdot 0 = 0.
```
So $`(-1)(-1)`$ must be the number that cancels $`(-1)(1) = -1`$, namely $`+1`$. If it were anything else, the familiar rules of arithmetic would break.

### Powers and absolute values of negatives

A negative base raised to a whole-number power follows the sign rules: an *even* power is positive and an *odd* power is negative.
``` math
(-2)^2 = 4, \qquad (-2)^3 = -8, \qquad (-2)^4 = 16.
```
Negative *exponents* are different: they produce reciprocals, not negative results, so $`2^{-3} = \frac{1}{8} > 0`$. The absolute value ignores the sign altogether: $`|{-7}| = 7`$ and $`|3 - 8| = |{-5}| = 5`$. Finally, remember that the square root of a negative number is not real; $`\sqrt{-4}`$ requires the imaginary unit $`i`$ from Chapter 1, giving $`2i`$.

> **Example: A longer calculation with signs**
>
> Evaluate $`(-4) \times (-3) + (-2) \times 5 - (-6)`$.
>
> Products first: $`(-4)(-3) = 12`$ and $`(-2)(5) = -10`$. Then $`12 + (-10) - (-6) = 12 - 10 + 6 = 8`$.

### Negative numbers and remainders

The remainder of a negative number needs care, because different languages follow different conventions. Python always returns a remainder with the sign of the divisor, so that $`a = bq + r`$ with $`0 \le r < b`$ for positive $`b`$. For example,
``` math
-7 = 3 \times (-3) + 2 \quad\Longrightarrow\quad \texttt{-7 // 3} = -3, \quad \texttt{-7 \% 3} = 2.
```
Languages such as C and Java truncate the quotient toward zero and so give $`-7 \,\%\, 3 = -1`$. The same expression has different values on different platforms.

> **Common Pitfall: Distributing a minus sign**
>
> A minus sign in front of a parenthesis applies to *every* term inside: $`-(x - 3) = -x + 3`$, not $`-x - 3`$. In code, `loss = a - (b - c)` is not the same as `a - b - c`. Dropping a sign this way is one of the most common errors in hand-derived formulas.

> **AI Connection: Negatives in gradient descent**
>
> Training a model usually means repeating the update $`w \leftarrow w - \eta g`$, where $`\eta > 0`$ is the learning rate and $`g`$ is the gradient. If $`w = 2`$, $`\eta = 0.1`$, and the gradient is $`g = -4`$, then
> ``` math
> w \leftarrow 2 - 0.1 \times (-4) = 2 + 0.4 = 2.4.
> ```
> Subtracting a negative gradient moves the weight *up*, and subtracting a positive gradient moves it *down*; in both cases the weight moves in the direction that reduces the loss. Flipping this sign by accident makes a model climb the loss instead of descending it.

## Applications in AI

The tools of this chapter appear in nearly every line of an AI program. Here are the most important cases.

### Weighted sums: the artificial neuron

The basic computation of a neuron is a **weighted sum** followed by a nonlinear function. With inputs $`x_1, x_2`$, weights $`w_1, w_2`$, and bias $`b`$,
``` math
z = w_1 x_1 + w_2 x_2 + b.
```
Notice that the order of operations tells us to multiply before adding.

> **Example: One neuron**
>
> Let $`w = (0.5, -1.2)`$, $`x = (2, 3)`$, and $`b = 0.4`$. Then
> ``` math
> z = 0.5 \times 2 + (-1.2) \times 3 + 0.4 = 1 - 3.6 + 0.4 = -2.2.
> ```
> The **ReLU** activation $`\max(0, z)`$ outputs $`0`$ because $`z`$ is negative, while the sigmoid of Chapter 1 gives $`\sigma(-2.2) = \frac{1}{1 + e^{2.2}} \approx \frac{1}{10.03} \approx 0.10`$.

The same computation in Python reads as follows. Notice the parentheses in the sigmoid: they are essential.

    import numpy as np

    w = np.array([0.5, -1.2])
    x = np.array([2.0, 3.0])
    b = 0.4

    z = w @ x + b                  # multiplication before addition
    relu = max(0.0, z)
    sigmoid = 1 / (1 + np.exp(-z)) # parentheses group the denominator

    print(round(z, 2), relu, round(sigmoid, 4))   # -2.2 0.0 0.0998

Without the parentheses, `1 / 1 + np.exp(-z)` would compute $`\frac{1}{1} + e^{-z}`$, which is a completely different function. Also note that the unrounded value of `z` is $`-2.1999999999999997`$: a reminder of floating-point error from Chapter 1.

### Loss functions: squares and absolute values

A **loss function** measures how wrong a model is. Take the errors $`e_i = y_i - \hat{y}_i`$ between true values and predictions. Some errors are positive and others negative, so simply adding them lets them cancel: errors of $`+2`$ and $`-2`$ sum to $`0`$, although both predictions are wrong. To prevent cancellation we square or take absolute values:
``` math
\text{MSE} = \frac{1}{n}\sum_{i=1}^{n} (y_i - \hat{y}_i)^2, \qquad \text{MAE} = \frac{1}{n}\sum_{i=1}^{n} |y_i - \hat{y}_i|.
```

> **Example: Mean squared error**
>
> Let $`y = (3, -0.5, 2, 7)`$ and $`\hat{y} = (2.5, 0, 2, 8)`$. The errors are $`0.5`$, $`-0.5`$, $`0`$, $`-1`$. Their squares are $`0.25`$, $`0.25`$, $`0`$, $`1`$, which sum to $`1.5`$. Therefore $`\text{MSE} = 1.5 / 4 = 0.375`$. The MAE of the same data is $`(0.5 + 0.5 + 0 + 1)/4 = 0.5`$.

Squaring has a side effect: it punishes large errors much more than small ones, so the MSE is more sensitive to outliers than the MAE.

### Logarithms and numerical stability

Probabilities lie between $`0`$ and $`1`$, and a model often needs the probability of an entire dataset, which is the *product* of many probabilities. Multiplying $`1000`$ probabilities of $`0.1`$ gives $`10^{-1000}`$, far below the smallest positive `float64` number (about $`10^{-308}`$); the computer returns $`0`$. This is the underflow mentioned in Chapter 1. The cure is to take logarithms and *add*:
``` math
\ln\!\bigl(0.1^{1000}\bigr) = 1000 \ln 0.1 \approx 1000 \times (-2.3026) = -2302.6.
```
This number is perfectly representable. For this reason almost all probabilistic models in practice work with **log-probabilities**.

A second example is the **softmax** function, which converts scores $`x_1, \dots, x_k`$ to probabilities:
``` math
\text{softmax}(x)_i = \frac{e^{x_i}}{\sum_{j} e^{x_j}}.
```
For $`x = (1000, 1001)`$ the numbers $`e^{1000}`$ and $`e^{1001}`$ overflow in `float64` (the limit is about $`e^{709}`$), giving `inf / inf = nan`. The fix uses a rule of exponents: subtracting any constant $`c`$ from all scores leaves the result unchanged. Choosing $`c = \max_j x_j`$ gives $`x - c = (-1, 0)`$, so
``` math
\text{softmax} = \left(\frac{e^{-1}}{e^{-1} + 1}, \frac{1}{e^{-1} + 1}\right) \approx (0.269,\ 0.731).
```

    def softmax(x):
        x = np.asarray(x, dtype=float)
        e = np.exp(x - x.max())    # largest exponent is now e**0 = 1
        return e / e.sum()

    print(softmax([1000, 1001]))   # [0.26894142 0.73105858]

### Integer division and remainders: batching and indexing

Large datasets are processed in **batches**. With $`1000`$ training examples and a batch size of $`32`$, we compute `1000 // 32` $`= 31`$ full batches and `1000 % 32` $`= 8`$ examples left over, because $`1000 = 32 \times 31 + 8`$. Remainders also implement wrap-around behavior: `index % size` keeps an index inside an array of the given size, which is used in circular buffers, hash tables, and cyclic learning-rate schedules.

### Exponentials: decaying learning rates

Training often begins with a large learning rate that is gradually reduced. A common schedule is **exponential decay**,
``` math
\eta_t = \eta_0 \cdot \gamma^t, \qquad 0 < \gamma < 1.
```
With $`\eta_0 = 0.1`$ and $`\gamma = 0.9`$, after $`t = 3`$ steps we get $`\eta_3 = 0.1 \times 0.9^3 = 0.1 \times 0.729 = 0.0729`$. Here the order of operations matters: the exponent is evaluated first and only then multiplied by $`\eta_0`$.

### Back-of-the-envelope estimates

Scientific notation and estimation answer practical questions quickly. How much memory is needed to store the weights of a model with $`7 \times 10^9`$ parameters? In `float32` each parameter takes $`4`$ bytes, so
``` math
7 \times 10^9 \times 4 = 2.8 \times 10^{10} \text{ bytes} \approx 28 \text{ GB}.
```
In a 16-bit format (2 bytes per parameter) the figure halves to about $`14`$ GB. This single line of arithmetic tells you whether a model can fit on a given GPU, before you write any code. Remember that training needs additional memory for gradients and optimizer state, so the real requirement is several times larger.

### Putting it together

<div id="tab:concepts2">

| **Concept** | **Mathematical idea** | **Where it appears in AI** |
|:---|:---|:---|
| Order of operations | multiply before add; parentheses | neurons $`w\cdot x + b`$, sigmoid, bugs |
| Negative numbers | sign rules, opposites | gradient steps, errors, ReLU |
| Squares, absolute values | remove the sign | MSE and MAE losses |
| Exponents | $`a^n`$, $`e^x`$ | softmax, learning-rate decay |
| Logarithms | products $`\to`$ sums | log-probabilities, stability |
| Quotient and remainder | $`a = bq + r`$ | batching, indexing, hashing |
| Scientific notation | $`m \times 10^k`$ | parameter counts, memory |

Concepts of Chapter 2 and their roles in AI.

</div>

## Code Lab: Arithmetic and Order of Operations in Python

This lab lets you test every rule of the chapter on a real computer. You need Python 3.10 or newer and NumPy. The complete scripts (`lab1_arithmetic_operations.py` to `lab4_ai_applications.py`) and a Jupyter notebook are in the companion repository, in the folder `ch02_arithmetic_order_of_operations/`. Predict each output before you run the code.

### Lab 1: Arithmetic operations

    import math
    import numpy as np

    print((8 - 4) - 2, 8 - (4 - 2))        # 2 6      (not associative)
    print((8 / 4) / 2, 8 / (4 / 2))        # 1.0 4.0

    try:
        1 / 0.0
    except ZeroDivisionError as err:
        print(err)                         # float division by zero
    with np.errstate(divide="ignore", invalid="ignore"):
        print(np.float64(1) / 0.0, np.float64(0) / 0.0)    # inf nan

    print(divmod(17, 5))                   # (3, 2)   17 = 5*3 + 2
    print(2 ** 3 ** 2, (2 ** 3) ** 2)      # 512 64
    print(8 ** (2 / 3), 16 ** -0.5)        # 4.0 0.25
    print(math.log2(8), math.log10(1000), math.log2(1 / 8))   # 3.0 3.0 -3.0
    print(math.isclose(math.log(6 * 7), math.log(6) + math.log(7)))   # True

    params = 7e9                           # a 7-billion-parameter model
    for name, nbytes in (("float32", 4), ("float16", 2)):
        print(name, params * nbytes / 1e9, "GB")      # 28 GB and 14 GB

### Lab 2: A tool that shows the order of operations

Instead of memorizing precedence rules, we can ask Python how it *groups* an expression. The function below parses an expression with the standard `ast` module and prints it with parentheses around every operation.

    import ast

    OPS = {ast.Add: "+", ast.Sub: "-", ast.Mult: "*", ast.Div: "/",
           ast.FloorDiv: "//", ast.Mod: "

    def parenthesize(expr):
        def walk(node):
            if isinstance(node, ast.BinOp):
                return f"({walk(node.left)} {OPS[type(node.op)]} " \
                       f"{walk(node.right)})"
            if isinstance(node, ast.UnaryOp):
                sign = "-" if isinstance(node.op, ast.USub) else "+"
                return f"({sign}{walk(node.operand)})"
            if isinstance(node, ast.Constant):
                return repr(node.value)
            raise ValueError("unsupported syntax")
        return walk(ast.parse(expr, mode="eval").body)

    for e in ("3 + 4 * 2 - 6 / 3", "24 / 4 * 2", "2 ** 3 ** 2", "-3 ** 2"):
        print(e, "->", parenthesize(e), "=", eval(e))

The output is

    3 + 4 * 2 - 6 / 3 -> ((3 + (4 * 2)) - (6 / 3)) = 9.0
    24 / 4 * 2        -> ((24 / 4) * 2) = 12.0
    2 ** 3 ** 2       -> (2 ** (3 ** 2)) = 512
    -3 ** 2           -> (-(3 ** 2)) = -9

Every rule of Section 2.3 is visible: multiplication and division group before addition and subtraction, equal-priority operations group from the left, exponents group from the right, and the minus sign applies *after* the exponent. Try the ambiguous expression `8 / 2 * (2 + 2)` and compare it with `8 / (2 * (2 + 2))`.

### Lab 3: Negative numbers and remainders

    print(-5 ** 2, (-5) ** 2, 2 ** -3)          # -25 25 0.125
    print(-7 // 3, -7 
    print(math.fmod(-7, 3))                     # -1.0   (C-style remainder)
    q, r = divmod(-7, 3)
    print(3 * q + r)                            # -7     (the identity still holds)

    print((-4) ** 0.5)          # (1.2246e-16+2j): complex, not an error
    try:
        math.sqrt(-4)
    except ValueError as err:
        print(err)                              # math domain error

    a, b, c = 10, 6, 2
    print(a - (b - c), a - b - c)               # 6 2

    for w, lr, g in ((2.0, 0.1, -4.0), (-1.5, 0.2, 3.0)):
        print(w - lr * g)                       # 2.4 and -2.1

### Lab 4: Arithmetic in AI code

We now implement the building blocks of Section 2.5 and test them on the examples from the text.

    def neuron(w, x, b):
        z = float(np.dot(w, x) + b)
        return z, max(0.0, z), 1 / (1 + math.exp(-z))

    def mse(y, y_hat):
        return float(np.mean((np.asarray(y, float) - np.asarray(y_hat, float)) ** 2))

    print(neuron([0.5, -1.2], [2.0, 3.0], 0.4))   # z = -2.2, ReLU 0.0, sigmoid 0.0998
    print(mse([3, -0.5, 2, 7], [2.5, 0, 2, 8]))   # 0.375

Next, a naive softmax and its stable version.

    def softmax_naive(x):
        e = np.exp(np.asarray(x, float))
        return e / e.sum()

    def softmax(x):
        x = np.asarray(x, float)
        e = np.exp(x - x.max())          # largest exponent is now e**0 = 1
        return e / e.sum()

    with np.errstate(over="ignore", invalid="ignore"):
        print(softmax_naive([1000, 1001]))        # [nan nan]
    print(softmax([1000, 1001]))                  # [0.26894142 0.73105858]
    print(0.1 ** 1000, 1000 * math.log(0.1))      # 0.0 -2302.58...

Finally, batching, a decaying learning rate, and the effect of the order of summation.

    print(divmod(1000, 32))                       # (31, 8)
    print([round(0.1 * 0.9 ** t, 4) for t in range(4)])  # [0.1, 0.09, 0.081, 0.0729]

    print((1e16 + 1) - 1e16, (1e16 - 1e16) + 1)   # 0.0 1.0

    def kahan_sum(xs):
        total = comp = 0.0
        for v in xs:
            y = v - comp
            t = total + y
            comp = (t - total) - y
            total = t
        return total

    xs = [0.1] * 1_000_000
    plain = 0.0
    for v in xs:
        plain += v
    print(plain)             # 100000.00000133288 : error from a million additions
    print(kahan_sum(xs))     # 100000.0

> **AI Connection: What the lab shows**
>
> A naive softmax returns `nan` for large scores, while subtracting the maximum gives the correct answer. Adding a million copies of $`0.1`$ one at a time drifts away from the true total $`100{,}000`$, but compensated (Kahan) summation fixes this. Python $`3.12`$ and later already use a compensated algorithm inside the built-in `sum`, so a plain loop is needed to see the drift. Numerical libraries rely on exactly such techniques.

### Lab exercises

1.  **(Basic)** Write `quotient_remainder(a, b)` for $`b > 0`$ and any integer $`a`$, using only addition and subtraction, so that $`a = bq + r`$ with $`0 \le r < b`$. Check it against `divmod` for $`-40 \le a \le 40`$.

2.  **(Applied)** Write `c_style_remainder(a, b)` that returns a remainder with the sign of $`a`$, using Python’s `%`. Compare it with `math.fmod`.

3.  **(Applied)** Implement a stable `log_sum_exp(xs)` $`= \log\sum_i e^{x_i}`$ by subtracting the maximum, and verify it on `[1000, 1001]`.

4.  **(Applied)** Use your answer to L3 to write `log_softmax(xs)`, and check that the exponentials of its output sum to $`1`$.

5.  **(Coding)** Implement Kahan summation and compare it with a plain `total += v` loop on `[0.1] * 1_000_000`.

6.  **(Challenge)** Write `to_base(n, base)` that converts a non-negative integer to a string in any base from $`2`$ to $`16`$ using repeated division with remainder. Compare it with `bin`, `oct`, and `hex`, and explain how the algorithm uses $`n = bq + r`$.

## Common Mistakes to Avoid

1.  **Ignoring left-to-right order.** $`24 \div 4 \times 2 = 12`$, not $`3`$, and $`10 - 4 + 3 = 9`$, not $`3`$.

2.  **Misreading $`-3^2`$.** It equals $`-9`$; the number $`9`$ is $`(-3)^2`$.

3.  **Forgetting parentheses in code.** `a + b / c + d` is not `(a + b) / (c + d)`.

4.  **Losing a sign when removing parentheses.** $`-(x - 3) = -x + 3`$.

5.  **Mixing up the effects of a negative exponent.** $`2^{-3}`$ is $`\frac{1}{8}`$, not $`-8`$.

6.  **Splitting sums inside powers and roots.** $`\sqrt{a^2 + b^2} \neq a + b`$ and $`(a + b)^2 \neq a^2 + b^2`$ in general.

7.  **Assuming remainders of negative numbers are portable.** `-7 % 3` is $`2`$ in Python but $`-1`$ in C.

8.  **Trusting floating-point arithmetic to follow the laws of real numbers.** Order of summation can change the result.

9.  **Taking the logarithm of zero or a negative number.** Add a small constant or clip the input if this can happen in your data.

## Summary

In this chapter we reviewed the arithmetic that underlies every formula in AI. Addition and multiplication obey the commutative, associative, and distributive laws, while subtraction and division are best understood as addition of the opposite and multiplication by the reciprocal. Integer division splits a number into a quotient and a remainder, exponents express repeated multiplication, and logarithms invert them and convert products into sums. The order of operations (parentheses, exponents, multiplication and division, addition and subtraction, with ties broken from left to right) gives every expression a single meaning, and code follows nearly the same rules with a few traps of its own. We also reviewed the sign rules for negative numbers.

In AI these ideas appear everywhere: in weighted sums, loss functions, gradient updates, softmax and log-probabilities, batching, and memory estimates. Combined with the warning from Chapter 1 that computers only approximate real numbers, they explain many numerical bugs in practice.

The next chapter extends our toolkit to fractions, decimals, and percents.

### Key terms

sum, difference, product, quotient; opposite, reciprocal; commutative, associative, distributive laws; quotient and remainder, modulo; exponent, base, root; logarithm, natural logarithm; scientific notation; order of operations (PEMDAS); left-to-right rule; unary minus; absolute value; underflow, overflow; softmax; loss function.

## Exercises

1.  Evaluate $`7 + 3 \times 4 - 2`$.

2.  Evaluate $`(7 + 3) \times (4 - 2)`$.

3.  Evaluate $`24 \div 4 \div 2`$ and $`24 \div (4 \div 2)`$. Why do the answers differ?

4.  Evaluate $`2 + 3 \times 4^2 \div 6 - 1`$.

5.  Evaluate $`-5^2`$, $`(-5)^2`$, and $`(-2)^3`$.

6.  Evaluate $`2^{3^2}`$ and $`(2^3)^2`$.

7.  Evaluate $`(-4) \times (-3) + (-2) \times 5 - (-6)`$.

8.  Evaluate $`|3 - 8| - 3 \times |{-2}|`$.

9.  Simplify $`\dfrac{2^5 \cdot 2^{-3}}{2^2}`$.

10. Compute $`\log_2 64`$, $`\log_{10} 0.001`$, and $`\ln e^3`$.

11. Find the quotient and remainder when $`47`$ is divided by $`5`$, and check that $`47 = 5q + r`$.

12. What do `-17 // 5` and `-17 % 5` evaluate to in Python?

13. A neuron has weights $`w = (2, -1, 0.5)`$, inputs $`x = (1, 4, -2)`$, and bias $`b = -1`$. Compute $`z = w \cdot x + b`$ and the ReLU output $`\max(0, z)`$.

14. Compute the mean squared error for $`y = (1, 3, 5)`$ and $`\hat{y} = (2, 3, 2)`$.

15. In gradient descent $`w \leftarrow w - \eta g`$, let $`w = -1.5`$, $`\eta = 0.2`$, and $`g = 3`$. Find the new value of $`w`$.

16. The probability of each of $`1000`$ independent events is $`0.05`$. Explain why multiplying all the probabilities underflows in `float64`, and compute the log-probability of all events occurring together.

17. **Challenge.** Show that $`\text{softmax}(x - c) = \text{softmax}(x)`$ for any constant $`c`$, using the laws of exponents.

### Answers to exercises

1.  $`7 + 12 - 2 = 17`$.

2.  $`10 \times 2 = 20`$.

3.  $`24 \div 4 \div 2 = 6 \div 2 = 3`$, while $`24 \div (4 \div 2) = 24 \div 2 = 12`$. Division is not associative, so grouping matters.

4.  $`4^2 = 16`$; $`3 \times 16 = 48`$; $`48 \div 6 = 8`$; so $`2 + 8 - 1 = 9`$.

5.  $`-5^2 = -25`$, $`(-5)^2 = 25`$, and $`(-2)^3 = -8`$.

6.  $`2^{3^2} = 2^9 = 512`$ and $`(2^3)^2 = 8^2 = 64`$.

7.  $`12 + (-10) + 6 = 8`$.

8.  $`|3 - 8| = 5`$ and $`3 \times |{-2}| = 6`$, so the result is $`5 - 6 = -1`$.

9.  $`2^{5 - 3 - 2} = 2^0 = 1`$.

10. $`\log_2 64 = 6`$ (since $`2^6 = 64`$), $`\log_{10} 0.001 = -3`$, and $`\ln e^3 = 3`$.

11. $`q = 9`$ and $`r = 2`$, since $`5 \times 9 + 2 = 47`$.

12. $`-17 // 5 = -4`$ and $`-17 \,\%\, 5 = 3`$, because $`-17 = 5 \times (-4) + 3`$.

13. $`z = 2(1) + (-1)(4) + 0.5(-2) + (-1) = 2 - 4 - 1 - 1 = -4`$. Then $`\max(0, -4) = 0`$.

14. The errors are $`-1, 0, 3`$, so the squares are $`1, 0, 9`$ and $`\text{MSE} = 10/3 \approx 3.33`$.

15. $`w \leftarrow -1.5 - 0.2 \times 3 = -1.5 - 0.6 = -2.1`$.

16. $`0.05^{1000} = 10^{1000 \log_{10} 0.05} \approx 10^{-1301}`$, which is smaller than the smallest positive `float64` number, so the product becomes $`0`$. The log-probability is $`1000 \ln 0.05 \approx 1000 \times (-2.9957) = -2995.7`$.

17. $`\dfrac{e^{x_i - c}}{\sum_j e^{x_j - c}} = \dfrac{e^{-c}\, e^{x_i}}{e^{-c} \sum_j e^{x_j}} = \dfrac{e^{x_i}}{\sum_j e^{x_j}}`$, since the factor $`e^{-c}`$ is common to the numerator and every term of the denominator and cancels.

## References

- Stewart, J. (2015). *Precalculus: Mathematics for Calculus*. Cengage Learning.

- Rosen, K. H. (2018). *Discrete Mathematics and Its Applications*. McGraw-Hill Education.

- Graham, R. L., Knuth, D. E., and Patashnik, O. (1994). *Concrete Mathematics*. Addison-Wesley.

- Siadati, S. (2021). *Mathematical and statistical foundations of AI*. https://doi.org/10.5281/zenodo.15713364

- Goldberg, D. (1991). What every computer scientist should know about floating-point arithmetic. *ACM Computing Surveys*, 23(1), 5–48.

- Goodfellow, I., Bengio, Y., and Courville, A. (2016). *Deep Learning*, Chapter 4: Numerical Computation. MIT Press.

- Python Software Foundation. *The Python Language Reference: Expressions (operator precedence)*. <https://docs.python.org/3/reference/expressions.html>

# Fractions, Decimals, and Percents

## Introduction

Fractions, decimals, and percents are three ways of writing the same thing: *a part of a whole*. The fraction $`\frac{3}{4}`$, the decimal $`0.75`$, and the percent $`75\%`$ are one number wearing three different outfits. Each outfit is convenient in a different situation. Fractions are exact and reveal structure; decimals are what computers calculate with; percents are what people read in reports and dashboards.

In AI, nearly every quantity that matters is a part of a whole. Accuracy is the fraction of predictions that are correct. A training set is a fraction of the data. A dropout rate is the fraction of neurons switched off. A probability is a number between $`0`$ and $`1`$, which is to say a fraction of certainty. A model that is “$`12\%`$ better” than another needs a precise meaning, and a careless reading of a percent change has led many a practitioner to a wrong conclusion. This chapter gives you the vocabulary and the habits to avoid those mistakes.

### Why start here?

Fractions, decimals, and percents look like school mathematics, so it is tempting to skip them. Yet the most common errors in evaluation reports are errors at this level: averaging two accuracies computed on datasets of different sizes, confusing a drop of $`5`$ percentage points with a drop of $`5\%`$, rounding a loss before comparing it with a threshold, or forgetting that $`0.1`$ cannot be stored exactly in binary. Why does “$`99\%`$ accurate” sometimes describe a useless model? Why is the average of $`80\%`$ and $`90\%`$ not always $`85\%`$? The answers are in this chapter.

### What you will learn

By the end of this chapter you should be able to:

- simplify, compare, add, subtract, multiply, and divide fractions, and explain why each procedure works;

- convert between fractions, decimals, and percents, including repeating decimals, and round numbers sensibly;

- explain why computers cannot store most decimal fractions exactly, and compare decimal numbers safely in code;

- compute percentages of quantities, percent changes, and successive percent changes, and distinguish percent from percentage points;

- read and report evaluation metrics (accuracy, precision, recall, F1) as fractions and percents, and recognize when they mislead;

- recognize these ideas in data splits, dropout, ensembles, feature scaling, smoothing, and quantization.

### How to read this chapter

As before, definitions are in blue boxes, worked examples in gray boxes, “AI Connection” boxes in green, and common pitfalls in red. Try each example yourself before reading the solution. A few short Python snippets appear in the text; a full code lab for this chapter is in the companion repository. Exercises with complete answers close the chapter.

## Understanding Fractions

A **fraction** describes a part of a whole using two integers written as $`\frac{a}{b}`$ with $`b \neq 0`$. The **denominator** $`b`$ says into how many equal parts the whole is divided, and the **numerator** $`a`$ says how many of those parts we take. In $`\frac{2}{5}`$ the whole is cut into $`5`$ equal parts and we take $`2`$ of them. A fraction is also a division: $`\frac{a}{b} = a \div b`$. Both readings are useful, and moving between them is the key skill of this section.

In data work this appears constantly. If $`2`$ of $`5`$ labeled samples are wrong, the error rate is $`\frac{2}{5}`$. If a model classifies $`7`$ of $`10`$ test images correctly, its accuracy is $`\frac{7}{10}`$.

### Types of fractions

A **proper fraction** has a numerator smaller than its denominator, such as $`\frac{3}{8}`$; its value is less than $`1`$. An **improper fraction** has a numerator at least as large as its denominator, such as $`\frac{9}{4}`$; its value is at least $`1`$. A **mixed number** combines a whole number and a proper fraction: $`2\frac{1}{4}`$ means $`2 + \frac{1}{4}`$. The two forms are easy to convert:
``` math
2\tfrac{1}{4} = \frac{2 \cdot 4 + 1}{4} = \frac{9}{4}, \qquad \frac{17}{5} = 3 + \frac{2}{5} = 3\tfrac{2}{5},
```
where in the second case we divided $`17`$ by $`5`$ and obtained quotient $`3`$ and remainder $`2`$ (the division with remainder of Chapter 2). Improper fractions are easier to compute with; mixed numbers are easier to picture.

### Equivalent fractions and simplifying

Different fractions can describe the same amount. Cutting a whole into $`8`$ parts and taking $`6`$ gives exactly as much as cutting it into $`4`$ parts and taking $`3`$ (Figure <a href="#fig:fracbars" data-reference-type="ref" data-reference="fig:fracbars">3.1</a>). We call $`\frac{6}{8}`$ and $`\frac{3}{4}`$ **equivalent**.

<figure id="fig:fracbars" data-latex-placement="H">
<p>*[Figure omitted in the Markdown version; see the PDF.]*</p>
<figcaption>Equivalent fractions as shaded parts of a bar. The top three bars all show one half; the bottom three all show three quarters.</figcaption>
</figure>

> **Definition: Equivalent fractions**
>
> Two fractions $`\frac{a}{b}`$ and $`\frac{c}{d}`$ are **equivalent** if $`ad = bc`$. Multiplying or dividing the numerator and denominator by the same nonzero integer $`k`$ gives an equivalent fraction:
> ``` math
> \frac{a}{b} = \frac{ka}{kb}.
> ```

A fraction is in **lowest terms** (or *simplified*) when its numerator and denominator have no common factor except $`1`$. To simplify, divide both by their **greatest common divisor** (GCD). The GCD can be found quickly with **Euclid’s algorithm**: replace the pair $`(a, b)`$ by $`(b, r)`$, where $`r`$ is the remainder of $`a`$ divided by $`b`$, and repeat until the remainder is $`0`$; the last nonzero remainder is the GCD.

> **Example: Simplifying with Euclid’s algorithm**
>
> Simplify $`\frac{48}{18}`$. Divide: $`48 = 2 \cdot 18 + 12`$, then $`18 = 1 \cdot 12 + 6`$, then $`12 = 2 \cdot 6 + 0`$. The last nonzero remainder is $`6`$, so $`\gcd(48, 18) = 6`$ and
> ``` math
> \frac{48}{18} = \frac{48 \div 6}{18 \div 6} = \frac{8}{3}.
> ```

### Comparing fractions

Which is larger, $`\frac{5}{7}`$ or $`\frac{7}{10}`$? The denominators differ, so we cannot compare numerators directly. The quickest method is **cross-multiplication**. For positive denominators,
``` math
\frac{a}{b} < \frac{c}{d} \iff ad < bc.
```
Here $`5 \cdot 10 = 50`$ and $`7 \cdot 7 = 49`$, so $`50 > 49`$ and therefore $`\frac{5}{7} > \frac{7}{10}`$. (Check: $`\frac{5}{7} \approx 0.714`$ and $`\frac{7}{10} = 0.7`$.) Another method is to rewrite both fractions with a common denominator. Figure <a href="#fig:fraclines" data-reference-type="ref" data-reference="fig:fraclines">3.2</a> places some familiar fractions on the number line, with their decimal values, so you can see their order.

<figure id="fig:fraclines" data-latex-placement="H">
<p>*[Figure omitted in the Markdown version; see the PDF.]*</p>
<figcaption>Common fractions on the number line between <span class="math inline">0</span> and <span class="math inline">1</span>, with their decimal values.</figcaption>
</figure>

### Operations with fractions

##### Adding and subtracting.

Fractions can be added only when they describe parts of the same size, that is, when they have a **common denominator**. The simplest choice is the **least common multiple** (LCM) of the denominators. To add $`\frac{1}{4}`$ and $`\frac{1}{6}`$, note that $`\operatorname{lcm}(4, 6) = 12`$, so
``` math
\frac{1}{4} + \frac{1}{6} = \frac{3}{12} + \frac{2}{12} = \frac{5}{12}.
```
In general, $`\frac{a}{b} + \frac{c}{d} = \frac{ad + bc}{bd}`$, and the result may then be simplified. Subtraction works the same way: $`\frac{5}{6} - \frac{3}{8} = \frac{20}{24} - \frac{9}{24} = \frac{11}{24}`$.

##### Multiplying.

Multiplication is simpler: multiply numerators and multiply denominators.
``` math
\frac{2}{3} \times \frac{3}{5} = \frac{6}{15} = \frac{2}{5}.
```
It helps to cancel common factors first: in $`\frac{2}{3} \times \frac{3}{5}`$ the $`3`$’s cancel immediately, giving $`\frac{2}{5}`$. Multiplying a fraction by a fraction means “take a part of a part”: $`\frac{1}{2}`$ of $`\frac{1}{3}`$ is $`\frac{1}{6}`$.

##### Dividing.

To divide by a fraction, multiply by its **reciprocal** (the fraction turned upside down):
``` math
\frac{4}{7} \div \frac{2}{3} = \frac{4}{7} \times \frac{3}{2} = \frac{12}{14} = \frac{6}{7}.
```
Why does this work? Dividing by $`\frac{2}{3}`$ asks “how many two-thirds fit?” and there are $`\frac{3}{2}`$ of them in each whole, so we multiply by $`\frac{3}{2}`$.

> **Example: Mixed numbers in a calculation**
>
> Compute $`2\frac{1}{2} \times 1\frac{1}{3}`$. Convert to improper fractions: $`\frac{5}{2} \times \frac{4}{3} = \frac{20}{6} = \frac{10}{3} = 3\frac{1}{3}`$. Never multiply the whole parts and the fraction parts separately: that would give $`2 \times 1 + \frac{1}{2} \times \frac{1}{3} = 2\frac{1}{6}`$, which is wrong.

> **Common Pitfall: Adding numerators and denominators**
>
> A very common mistake is $`\frac{1}{4} + \frac{1}{6} = \frac{2}{10}`$. This is wrong: it is smaller than $`\frac{1}{4}`$ alone! Always find a common denominator first. (The operation that does add numerators and denominators has a use in statistics, as we see next, but it is *not* addition of fractions.)

### Pooling fractions: why averages of rates can mislead

Suppose model A classifies $`8`$ of $`10`$ test images correctly and model B classifies $`90`$ of $`100`$ correctly. What is their combined accuracy? The tempting answer is to average the two accuracies: $`\frac{0.8 + 0.9}{2} = 0.85`$. But the combined accuracy of the $`110`$ images is
``` math
\frac{8 + 90}{10 + 100} = \frac{98}{110} = \frac{49}{55} \approx 0.891.
```
The two answers differ because the datasets have different sizes; the second answer weights each image equally, while the first weights each *model* equally. The first is called a **macro average** and the second a **micro average** (or pooled rate). The pooled fraction always lies between the two individual fractions, a fact you will prove in Exercise 28.

> **AI Connection: Micro versus macro averaging**
>
> Evaluation libraries often report both averages, for example when a classifier is evaluated on several classes or several test sets of different sizes. A macro average treats every group as equally important and so lets a tiny group have a large effect; a micro average treats every example as equally important and so is dominated by the large groups. Neither is “correct”: choose the one that matches the question you are asking, and say which you used.

### Fractions as probabilities

Fractions are the natural way to express probabilities when outcomes can be counted. The probability of drawing a heart from a standard deck is $`\frac{13}{52} = \frac{1}{4}`$, and the probability of a fair die showing an even number is $`\frac{3}{6} = \frac{1}{2}`$. Keeping probabilities as fractions has one real advantage: the arithmetic is exact. When $`\frac{1}{3}`$ and $`\frac{1}{6}`$ are added, the result is exactly $`\frac{1}{2}`$, whereas in decimals we would have to round $`0.3333\ldots + 0.1666\ldots`$ and could end up with $`0.4999`$. We return to probabilities in a later chapter; for now remember that a probability is simply a fraction between $`0`$ and $`1`$.

## Understanding Decimals

A **decimal** writes a number using powers of ten. Each digit has a **place value**: in $`0.326`$ the digit $`3`$ is in the tenths place, $`2`$ in the hundredths, and $`6`$ in the thousandths, so
``` math
0.326 = \frac{3}{10} + \frac{2}{100} + \frac{6}{1000} = \frac{326}{1000} = \frac{163}{500}.
```
Decimals are ordinary fractions whose denominators are powers of $`10`$. This makes them convenient for calculation and comparison (the decimal point lines up the digits) and is why they are the form used by software.

### Converting fractions to decimals

To convert a fraction to a decimal, divide the numerator by the denominator (long division). For example,
``` math
\frac{5}{8} = 0.625, \qquad \frac{7}{10} = 0.7, \qquad \frac{3}{40} = 0.075, \qquad \frac{1}{3} = 0.333\ldots, \qquad \frac{1}{7} = 0.142857142857\ldots
```
Two things can happen. The division may stop, giving a **terminating decimal**, or it may never stop and instead repeat a block of digits forever, giving a **repeating decimal**. We write a bar over the repeating block: $`\frac{1}{3} = 0.\overline{3}`$ and $`\frac{1}{7} = 0.\overline{142857}`$.

Which fractions terminate? There is a neat rule.

> **Definition: Terminating decimals**
>
> A fraction in lowest terms has a terminating decimal expansion if and only if its denominator has no prime factors other than $`2`$ and $`5`$.

The reason is that a terminating decimal is a fraction with denominator $`10^k = 2^k 5^k`$. So $`\frac{3}{40}`$ terminates because $`40 = 2^3 \cdot 5`$, whereas $`\frac{1}{12}`$ does not because $`12 = 2^2 \cdot 3`$ contains the factor $`3`$; indeed $`\frac{1}{12} = 0.08\overline{3}`$. In Section 3.3.4 we will see that the same idea, with $`10`$ replaced by $`2`$, governs which numbers a computer can store exactly.

### Converting repeating decimals to fractions

Every repeating decimal is a fraction, and there is a simple trick to find it: multiply by a power of $`10`$ that shifts the repeating block, then subtract.

> **Example: Writing $`0.\overline{27}`$ as a fraction** Let $`x = 0.272727\ldots`$. The repeating block has two digits, so multiply by $`100`$: $`100x = 27.272727\ldots`$. Subtracting, $`100x - x = 27`$, so $`99x = 27`$ and
> ``` math
> x = \frac{27}{99} = \frac{3}{11}.
> ```

> **Example: A decimal that starts to repeat later**
>
> Let $`x = 0.1666\ldots`$. Multiply by $`10`$ and by $`100`$: $`10x = 1.666\ldots`$ and $`100x = 16.666\ldots`$. Subtracting, $`90x = 15`$, so $`x = \frac{15}{90} = \frac{1}{6}`$.

As a consequence, $`0.999\ldots = 1`$: with $`x = 0.999\ldots`$ we get $`10x - x = 9`$, so $`x = 1`$. The two expressions are two names of the same number.

### Rounding and significant figures

Many decimals are too long to use, so we **round** them. To round to $`n`$ decimal places, look at the digit that follows: if it is $`5`$ or more we round up, otherwise we round down. Thus $`3.14159`$ rounds to $`3.14`$ at two decimal places. We can also round to a number of **significant figures**, which counts digits starting from the first nonzero digit: $`0.004567`$ rounded to two significant figures is $`0.0046`$. Significant figures suit quantities of very different sizes, such as learning rates and losses.

What should happen at exactly the halfway point? The school rule rounds $`2.5`$ up to $`3`$, which has a hidden bias: halves are always pushed upward, so a long sum of rounded numbers drifts upward. Many programming languages therefore use **round half to even** (“banker’s rounding”), which sends a halfway value to the nearest even digit, so that rounding up and rounding down are equally frequent. In Python,

<div class="center">

`round(0.5)`, `round(1.5)`, `round(2.5)` give $`0`$, $`2`$, $`2`$.

</div>

> **Common Pitfall: Rounding too early**
>
> Round only when you present a result, never in the middle of a calculation. Rounding a loss from $`0.66667`$ to $`0.667`$ and then repeating this for hundreds of steps, or comparing a rounded value with a threshold, can change a conclusion. Keep full precision internally and round at the end.

### Floating-point considerations

In Chapter 1 we saw that computers store real numbers as floating-point numbers, and that `0.1 + 0.2 == 0.3` is `False`. We can now understand *why*. A computer stores numbers in binary, that is, in powers of $`2`$ instead of powers of $`10`$. The rule for terminating decimals carries over with $`10`$ replaced by $`2`$:

<div class="center">

*A fraction in lowest terms has a terminating binary expansion if and only if its denominator is a power of $`2`$.*

</div>

So $`\frac{1}{2} = 0.1_2`$, $`\frac{1}{4} = 0.01_2`$, and $`\frac{3}{8} = 0.011_2`$ are stored exactly. But $`0.1 = \frac{1}{10}`$ has the factor $`5`$ in its denominator and so repeats forever in binary:
``` math
0.1 = 0.0001\,1001\,1001\,1001\ldots_2 .
```
The computer must cut this expansion off, which means that the stored number is only very close to $`0.1`$. In Python we can look at what is actually stored:

    from fractions import Fraction
    from decimal import Decimal
    import numpy as np

    print(Fraction(0.1))   # 3602879701896397/36028797018963968
    print(Decimal(0.1))    # 0.1000000000000000055511151231257827...
    print(float(np.float32(0.1)))     # 0.10000000149011612

The stored value of $`0.1`$ is slightly larger than $`0.1`$, and the `float32` version is much further off than the `float64` one. Errors like this are tiny but they accumulate:

    total = 0.0
    for _ in range(10):
        total += 0.1
    print(total, total == 1.0)     # 0.9999999999999999 False

##### Comparing safely.

Never test floating-point numbers for exact equality. Use a tolerance, and remember that there are two kinds. An **absolute tolerance** says the numbers differ by less than a fixed amount; a **relative tolerance** says they differ by less than a small fraction of their size. A relative tolerance cannot work near zero (nothing is close to $`0`$ in relative terms), so robust code uses both, for example `math.isclose(a, b, rel_tol=1e-9, abs_tol=1e-12)`.

##### When exactness matters.

Python offers two exact alternatives. The `Fraction` type stores a numerator and a denominator, and the `Decimal` type stores decimal digits, which suits money:

    print(Fraction(1, 10) + Fraction(2, 10) == Fraction(3, 10))      # True
    print(Decimal("0.1") + Decimal("0.2") == Decimal("0.3"))         # True

Both are much slower than floating-point numbers, so they are used for accounting and small exact calculations, not for training models.

> **AI Connection: Float formats and rounding in model training**
>
> Deep learning frameworks use `float32` or even $`16`$-bit formats to save memory and time. The stored value of a weight is therefore a rounded version of the number the algorithm intended, and this rounding happens in every one of billions of operations. Training works anyway because the errors tend to be small and unbiased, but you should still expect results to differ slightly between machines, between GPU and CPU, and between runs that sum numbers in a different order. When you compare two losses for equality, as in an early-stopping rule, always use a tolerance.

## Understanding Percents

The word **percent** means “per hundred” (Latin *per centum*). A percent is a fraction whose denominator is $`100`$:
``` math
p\% = \frac{p}{100}.
```
So $`75\% = \frac{75}{100} = \frac{3}{4} = 0.75`$. The percent sign is just a notation for “divide by $`100`$”. Percents are popular because $`100`$ is a common reference that makes quantities easy to compare, and because people have a good intuition for them: “$`92\%`$ accuracy” is understood at once, while $`\frac{23}{25}`$ takes thought.

### Converting percents, decimals, and fractions

To convert a decimal to a percent, multiply by $`100`$, which moves the decimal point two places to the right: $`0.85 = 85\%`$ and $`0.045 = 4.5\%`$. To convert a percent to a decimal, divide by $`100`$, moving the point two places left: $`47\% = 0.47`$ and $`0.5\% = 0.005`$. To convert a fraction to a percent, first divide to get a decimal and then multiply by $`100`$: $`\frac{3}{5} = 0.6 = 60\%`$ and $`\frac{3}{8} = 0.375 = 37.5\%`$. Percents above $`100`$ are perfectly meaningful: $`125\% = 1.25 = \frac{5}{4}`$ means a quantity that is one and a quarter times the reference.

### Finding a percent of a quantity

To find $`p\%`$ of a quantity, multiply the quantity by $`\frac{p}{100}`$. Three questions come up all the time, and each is one equation:

- **What is $`p\%`$ of $`B`$?** Answer: $`\frac{p}{100} \cdot B`$. For example, $`15\%`$ of $`240`$ is $`0.15 \cdot 240 = 36`$.

- **What percent is $`A`$ of $`B`$?** Answer: $`\frac{A}{B} \cdot 100\%`$. For example, $`18`$ is $`\frac{18}{72} \cdot 100\% = 25\%`$ of $`72`$.

- **$`A`$ is $`p\%`$ of what number?** Answer: $`\frac{A}{p/100}`$. For example, if $`60`$ is $`120\%`$ of a quantity, then the quantity is $`\frac{60}{1.2} = 50`$.

### Percent change

A very frequent calculation is the change of a quantity from an old value to a new value, expressed relative to the old value.

> **Definition: Percent change**
>
> ``` math
> \text{percent change} = \frac{\text{new} - \text{old}}{\text{old}} \times 100\%.
> ```
> A positive result is an increase and a negative result a decrease. The reference value is always the *old* one.

> **Example: Loss decreased by $`12\%`$**
>
> A training loss falls from $`0.50`$ to $`0.44`$. The percent change is $`\frac{0.44 - 0.50}{0.50} \times 100\% = \frac{-0.06}{0.50} \times 100\% = -12\%`$. The loss has decreased by $`12\%`$ (that is, by $`0.06`$ in absolute terms).

##### Percent versus percentage points.

If accuracy improves from $`80\%`$ to $`86\%`$, there are two correct but different statements. The absolute change is $`6`$ **percentage points**. The relative change is $`\frac{86 - 80}{80} = 7.5\%`$. Reporting “accuracy improved by $`6\%`$” is ambiguous, and “improved by $`7.5\%`$” sounds like a different result altogether. Be explicit about which you mean.

> **Common Pitfall: Percent changes do not add**
>
> A quantity that rises by $`50\%`$ and then falls by $`50\%`$ does *not* return to its start: $`1.5 \times 0.5 = 0.75`$, a net loss of $`25\%`$. Percent changes are multiplicative, so successive changes must be multiplied, not added. Similarly, after a $`20\%`$ drop you need a $`25\%`$ rise to recover, because $`\frac{1}{0.8} = 1.25`$.

Successive percent changes are the basis of exponential decay, which we met in Chapter 2. If a learning rate is cut by $`10\%`$ at each epoch, it is multiplied by $`0.9`$ each time, and after $`t`$ epochs it is $`0.9^t`$ times its initial value (Figure <a href="#fig:decay" data-reference-type="ref" data-reference="fig:decay">3.3</a>). After $`5`$ epochs this is $`0.9^5 \approx 0.59`$, a total decrease of about $`41\%`$ and not $`5 \times 10\% = 50\%`$.

<figure id="fig:decay" data-latex-placement="H">
<p>*[Figure omitted in the Markdown version; see the PDF.]*</p>
<figcaption>Cutting a rate by <span class="math inline">10%</span> each epoch (blue) is not the same as subtracting <span class="math inline">10</span> percentage points each epoch (red dashed). The blue curve never reaches zero.</figcaption>
</figure>

### Applications in reporting

Percents dominate the way AI results are communicated. Accuracy, precision, recall, and F1 are all fractions of counts, and are usually printed as percents. Let us work through a concrete case with a **confusion matrix**, the table of counts of correct and incorrect predictions of a classifier. Suppose that a model screens $`1000`$ cases for a rare condition and produces these counts:

<div id="tab:confusion3">

|                       | **Predicted positive** | **Predicted negative** |
|:----------------------|:----------------------:|:----------------------:|
| **Actually positive** |      $`TP = 40`$       |      $`FN = 20`$       |
| **Actually negative** |      $`FP = 10`$       |      $`TN = 930`$      |

A confusion matrix for $`1000`$ cases ($`TP`$: true positives, $`FN`$: false negatives, $`FP`$: false positives, $`TN`$: true negatives).

</div>

The standard metrics are all fractions of these counts:
``` math
\begin{align*}
\text{accuracy} &= \frac{TP + TN}{TP + TN + FP + FN} = \frac{970}{1000} = 97\%,\\[2pt]
\text{precision} &= \frac{TP}{TP + FP} = \frac{40}{50} = 80\%, \qquad
\text{recall} = \frac{TP}{TP + FN} = \frac{40}{60} \approx 66.7\%,\\[2pt]
\text{F1} &= \frac{2\,TP}{2\,TP + FP + FN} = \frac{80}{110} \approx 72.7\%,\\[2pt]
\text{specificity} &= \frac{TN}{TN + FP} = \frac{930}{940} \approx 98.9\%.
\end{align*}
```
The F1 score is the harmonic mean of precision and recall, and the form above is a convenient way to compute it directly from the counts. Figure <a href="#fig:metrics" data-reference-type="ref" data-reference="fig:metrics">3.4</a> shows these numbers as a bar chart.

<figure id="fig:metrics" data-latex-placement="H">
<p>*[Figure omitted in the Markdown version; see the PDF.]*</p>
<figcaption>Metrics computed from Table <a href="#tab:confusion3" data-reference-type="ref" data-reference="tab:confusion3">3.1</a>. The dashed line is the accuracy of a model that always predicts “negative”.</figcaption>
</figure>

> **AI Connection: When $`97\%`$ accuracy is not impressive**
>
> Only $`60`$ of the $`1000`$ cases are positive, so a model that *always* predicts “negative” scores $`\frac{940}{1000} = 94\%`$ accuracy without detecting a single positive case. Our model’s $`97\%`$ is therefore only a modest improvement, and its recall of $`66.7\%`$ means that one third of the real positives are missed. When classes are imbalanced, accuracy hides the real story; report precision, recall, and the baseline alongside it.

Percents are also used to describe changes between experiments. Be careful with the direction: if the error rate drops from $`10\%`$ to $`5\%`$, accuracy has risen only from $`90\%`$ to $`95\%`$, a relative gain of $`5.6\%`$, but the number of mistakes has been *halved*, a relative reduction of $`50\%`$. Both descriptions are true, and each tells a different part of the story.

## Converting Among the Three Forms

The three representations are linked by a handful of simple operations, summarized in Figure <a href="#fig:convert" data-reference-type="ref" data-reference="fig:convert">3.5</a> and Table <a href="#tab:conv3" data-reference-type="ref" data-reference="tab:conv3">3.2</a>.

<figure id="fig:convert" data-latex-placement="H">
<p>*[Figure omitted in the Markdown version; see the PDF.]*</p>
<figcaption>Conversions between fractions, decimals, and percents.</figcaption>
</figure>

<div id="tab:conv3">

| **Fraction**     | **Decimal**        | **Percent**           |
|:-----------------|:-------------------|:----------------------|
| $`\frac{1}{2}`$  | $`0.5`$            | $`50\%`$              |
| $`\frac{1}{3}`$  | $`0.\overline{3}`$ | $`33.\overline{3}\%`$ |
| $`\frac{1}{4}`$  | $`0.25`$           | $`25\%`$              |
| $`\frac{1}{5}`$  | $`0.2`$            | $`20\%`$              |
| $`\frac{1}{8}`$  | $`0.125`$          | $`12.5\%`$            |
| $`\frac{1}{10}`$ | $`0.1`$            | $`10\%`$              |
| $`\frac{2}{3}`$  | $`0.\overline{6}`$ | $`66.\overline{6}\%`$ |
| $`\frac{3}{4}`$  | $`0.75`$           | $`75\%`$              |
| $`\frac{9}{10}`$ | $`0.9`$            | $`90\%`$              |
| $`\frac{5}{4}`$  | $`1.25`$           | $`125\%`$             |

Frequently used equivalents. It is worth knowing these by heart.

</div>

A useful habit is to keep probabilities and rates as decimals between $`0`$ and $`1`$ inside your code, and to convert to percents only when you print or plot. Mixing the two scales in one computation is a classic bug: if one function returns $`0.25`$ and another expects $`25`$, no error is raised, but every result is wrong by a factor of $`100`$.

## Applications in AI

Fractions, decimals, and percents appear at every stage of a machine-learning pipeline. This section gathers the most important cases.

### Splitting the data

A dataset is usually divided into a training set, a validation set, and a test set. The proportions are fractions, commonly written as percents: a $`70/15/15`$ split of $`10{,}000`$ examples gives $`7000`$, $`1500`$, and $`1500`$ examples. When the numbers do not divide evenly, the split must be rounded. With $`1234`$ examples and an $`80/20`$ split, $`0.8 \times 1234 = 987.2`$, so we use $`987`$ examples for training and the remaining $`247`$ for validation. The actual training fraction is $`\frac{987}{1234} \approx 79.98\%`$, not exactly $`80\%`$. In a classification problem we usually want each split to keep the *same class fractions* as the full dataset (a **stratified** split); otherwise a rare class may be almost missing from the validation set.

### Dropout and scaling

**Dropout** is a regularization technique that switches off each neuron with probability $`p`$ during training. A dropout rate of $`25\%`$ is $`p = 0.25`$, so each neuron is kept with probability $`1 - p = 0.75`$. In a layer of $`512`$ neurons about $`512 \times 0.75 = 384`$ are active at a time. To keep the expected size of a layer’s output unchanged, implementations scale the surviving outputs by the reciprocal of the keep probability, here $`\frac{1}{0.75} = \frac{4}{3} \approx 1.33`$. This is a place where the fraction form is cleaner than the decimal.

### Combining models: weights as fractions

In an **ensemble**, the predictions of several models are combined by a weighted average, with weights that are fractions summing to $`1`$. With three models and equal weights, each weight is $`\frac{1}{3}`$. Weights can also reflect confidence. If the models predict probabilities $`0.8`$, $`0.6`$, and $`0.9`$ for a class, and their weights are $`0.5`$, $`0.3`$, and $`0.2`$, the combined prediction is
``` math
0.5 \cdot 0.8 + 0.3 \cdot 0.6 + 0.2 \cdot 0.9 = 0.40 + 0.18 + 0.18 = 0.76.
```
Because the weights sum to $`1`$, the result always lies between the smallest and largest individual prediction.

### Scaling features to a fraction of the range

**Min–max scaling** rewrites a feature as the fraction of its range at which a value lies:
``` math
x' = \frac{x - x_{\min}}{x_{\max} - x_{\min}} \in [0, 1].
```
If ages in a dataset range from $`20`$ to $`60`$, the age $`35`$ becomes $`\frac{35 - 20}{60 - 20} = \frac{15}{40} = 0.375`$, which means “$`37.5\%`$ of the way from the youngest to the oldest person”. This puts all features on a common scale, which helps many training algorithms.

### Estimating probabilities from counts: smoothing

A spam filter estimates the probability that a word appears in a spam message by counting. If the word “prize” appears in $`6`$ of $`40`$ spam messages, the estimate is $`\frac{6}{40} = 15\%`$. But if a word never appears in a class, the estimate is $`0`$, and multiplying by $`0`$ wipes out all other evidence. **Laplace (add-one) smoothing** avoids this by adding one imaginary occurrence of each outcome:
``` math
\frac{\text{count} + 1}{\text{total} + 2}.
```
For “prize” we get $`\frac{6 + 1}{40 + 2} = \frac{7}{42} = \frac{1}{6} \approx 16.7\%`$, and for a word that appears in none of $`60`$ non-spam messages we get $`\frac{0 + 1}{60 + 2} = \frac{1}{62} \approx 1.6\%`$ instead of $`0`$. Notice the effect of the sample size: smoothing changes small samples a lot and large samples hardly at all.

### Quantization: percent reduction in memory

**Quantization** stores a model’s weights with fewer bits. Moving from $`32`$-bit floats to $`8`$-bit integers keeps $`\frac{8}{32} = \frac{1}{4} = 25\%`$ of the memory, a $`75\%`$ reduction. For a model with $`7 \times 10^9`$ parameters this means going from $`28`$ GB to $`7`$ GB. Note the two ways of saying it: “the model uses $`25\%`$ of the memory” and “the model uses $`75\%`$ less memory” describe the same change.

### Reporting probabilities as percents

A classifier’s output, such as $`0.826`$, is often shown to a user as “$`82.6\%`$ confident”. The conversion is trivial, but be careful with the meaning. A number that lies between $`0`$ and $`1`$ is not automatically a true probability: if, among all the cases where a model says “$`80\%`$”, only $`60\%`$ are really positive, the model is **poorly calibrated**. Calibration, and the effect of sample size on how much a reported fraction can be trusted ($`\frac{7}{10}`$ and $`\frac{700}{1000}`$ are both $`70\%`$, but they are far from equally reliable), are among the topics of the statistics books that follow this one.

### Putting it together

<div id="tab:concepts3">

| **Concept** | **Mathematical idea** | **Where it appears in AI** |
|:---|:---|:---|
| Fractions | $`\frac{a}{b}`$, common denominators | accuracy, error rates, probabilities |
| Pooling | $`\frac{a + c}{b + d}`$ | micro-averaged metrics |
| Decimals | place value, repeating expansions | losses, probabilities, hyperparameters |
| Floating point | binary expansions, tolerance | numerical stability, comparisons |
| Percents | $`\frac{p}{100}`$, percent change | reports, dashboards, learning curves |
| Percentage points | difference of two percents | comparing model accuracies |
| Successive changes | multiplication of factors | learning-rate decay |
| Weights as fractions | fractions summing to $`1`$ | ensembles, class weights |

Concepts of Chapter 3 and their roles in AI.

</div>

## Code Lab: Fractions, Decimals, and Percents in Python

This lab turns the chapter into running code. You need Python 3.10 or newer and NumPy. The complete scripts (`lab1_fractions.py` to `lab4_percents_and_ai.py`) and a Jupyter notebook are in the companion repository, in the folder `ch03_fractions_decimals_percents/`. Predict each output before you run the code.

### Lab 1: Fractions

Python’s `fractions` module does exact arithmetic with fractions. We also implement Euclid’s algorithm ourselves to see how simplifying works.

    from fractions import Fraction

    def euclid_gcd(a, b):
        a, b = abs(a), abs(b)
        while b:
            a, b = b, a 
        return a

    def simplify(a, b):
        g = euclid_gcd(a, b)
        a, b = a // g, b // g
        return (-a, -b) if b < 0 else (a, b)

    print(euclid_gcd(48, 18), simplify(48, 18), simplify(84, -36))
    # 6 (8, 3) (-7, 3)

    f = Fraction
    print(f(1, 4) + f(1, 6), f(5, 6) - f(3, 8))        # 5/12 11/24
    print(f(2, 3) * f(3, 5), f(4, 7) / f(2, 3))        # 2/5 6/7
    print((1 + 1) / (4 + 6), 1 / 4 + 1 / 6)   # 0.2 0.4166...: wrong vs right

Now the pooled average from Section 3.2. Model A gets $`8`$ of $`10`$ right and model B gets $`90`$ of $`100`$.

    macro = (8 / 10 + 90 / 100) / 2          # every model counts equally
    micro = (8 + 90) / (10 + 100)            # every example counts equally
    print(macro, round(micro, 4), f(98, 110))      # 0.85 0.8909 49/55

### Lab 2: Decimals and rounding

Long division tells us whether a decimal terminates or repeats: if a remainder appears for the second time, the digits from that point on repeat forever.

    def decimal_expansion(a, b):
        integer, r = divmod(a, b)
        digits, seen = [], {}
        while r != 0 and r not in seen:
            seen[r] = len(digits)
            r *= 10
            digits.append(str(r // b))
            r 
        if r == 0:
            return str(integer), "".join(digits), ""
        start = seen[r]
        return str(integer), "".join(digits[:start]), "".join(digits[start:])

    for a, b in ((5, 8), (3, 40), (1, 3), (1, 6), (1, 12), (1, 7), (4, 11)):
        i, non, rep = decimal_expansion(a, b)
        print(f"{a}/{b} = {i}." + non + (f"({rep})" if rep else ""))

The output is

    5/8 = 0.625      3/40 = 0.075     1/3 = 0.(3)      1/6 = 0.1(6)
    1/12 = 0.08(3)   1/7 = 0.(142857) 4/11 = 0.(36)

The fractions that terminate ($`\frac{5}{8}`$, $`\frac{3}{40}`$) are exactly those whose denominators contain only the prime factors $`2`$ and $`5`$. We can reverse the process with the shift-and-subtract trick of Section 3.3:

    def repeating_to_fraction(non_repeating, repeating):
        m, n = len(non_repeating), len(repeating)
        head = int(non_repeating or "0")
        if n == 0:
            return Fraction(head, 10 ** m)
        return Fraction(int(non_repeating + repeating) - head,
                        10 ** m * (10 ** n - 1))

    print(repeating_to_fraction("", "27"))     # 3/11
    print(repeating_to_fraction("1", "6"))     # 1/6
    print(repeating_to_fraction("08", "3"))    # 1/12
    print(repeating_to_fraction("", "9"))      # 1   (0.999... = 1)

Finally, rounding. Python’s built-in `round` uses round half to even, whereas the `decimal` module lets us choose the rule.

    from decimal import Decimal, ROUND_HALF_UP, ROUND_HALF_EVEN

    print(round(0.5), round(1.5), round(2.5))            # 0 2 2
    for mode in (ROUND_HALF_UP, ROUND_HALF_EVEN):
        print([str(Decimal(s).quantize(Decimal("1"), rounding=mode))
               for s in ("0.5", "1.5", "2.5")])
    # ['1', '2', '3']   (half up)
    # ['0', '2', '2']   (half even)
    print(round(0.125, 2), round(2.675, 2))              # 0.12 2.67

The last line holds a surprise: $`2.675`$ rounds to $`2.67`$, not $`2.68`$, because the stored binary value is slightly *below* $`2.675`$. The tie never really occurs. This leads directly to the next lab.

### Lab 3: Floating point and safe comparison

    import math
    import numpy as np
    from decimal import Decimal

    print(Fraction(0.1))          # 3602879701896397/36028797018963968
    print(Decimal(0.1))           # 0.1000000000000000055511151231257827...
    print(float(np.float32(0.1))) # 0.10000000149011612

    def exactly_representable(a, b):
        d = Fraction(a, b).denominator
        return d & (d - 1) == 0          # True when d is a power of two

    for a, b in ((1, 2), (3, 8), (1, 16), (1, 5), (1, 10), (1, 3)):
        print(f"{a}/{b}:", exactly_representable(a, b))
    # True True True False False False

The denominator of the stored fraction for $`0.1`$ is $`2^{55}`$, a power of two, which confirms that the computer stores a binary fraction close to, but not equal to, $`\frac{1}{10}`$. Next we see the accumulation of errors and learn how to compare safely.

    total = 0.0
    for _ in range(10):
        total += 0.1
    print(total, total == 1.0)                       # 0.9999999999999999 False

    print(math.isclose(0.1 + 0.2, 0.3))              # True
    print(math.isclose(1e-12, 0.0))                  # False: no relative closeness to 0
    print(math.isclose(1e-12, 0.0, abs_tol=1e-9))    # True

    print(Decimal("1.10") + Decimal("2.20"), 1.10 + 2.20)    # 3.30 3.3000000000000003

> **AI Connection: What the lab shows**
>
> The computer stores $`0.1`$ as a fraction with a power of two in the denominator, so most decimal fractions are only approximations. Comparisons need both a relative and an absolute tolerance, and exact types such as `Fraction` and `Decimal` are available when exactness matters more than speed.

### Lab 4: Percents and AI

We now implement the calculations of Sections 3.4 and 3.6.

    def percent_change(old, new):
        return (new - old) / old * 100

    def net_percent_change(changes):
        factor = 1.0
        for c in changes:
            factor *= 1 + c / 100            # percent changes multiply
        return (factor - 1) * 100

    print(percent_change(0.50, 0.44))         # -12.0
    print(percent_change(80, 86))             # 7.5   (6 percentage points)
    print(net_percent_change([50, -50]))      # -25.0
    print(net_percent_change([-10] * 5))      # -40.95...

Next, the confusion-matrix metrics of Table 3.1, including the always-negative baseline.

    def metrics(tp, fp, fn, tn):
        total = tp + fp + fn + tn
        ratio = lambda num, den: num / den if den else 0.0
        return {"accuracy":    ratio(tp + tn, total),
                "precision":   ratio(tp, tp + fp),
                "recall":      ratio(tp, tp + fn),
                "f1":          ratio(2 * tp, 2 * tp + fp + fn),
                "specificity": ratio(tn, tn + fp),
                "baseline":    ratio(max(tp + fn, tn + fp), total)}

    for name, value in metrics(40, 10, 20, 930).items():
        print(f"{name:<12}{value * 100:.1f}
    # accuracy 97.0
    # f1 72.7

Finally, a collection of small calculations from the applications section.

    import math

    def split_sizes(n, fractions):
        sizes = [math.floor(n * f + 1e-9) for f in fractions[:-1]]
        return tuple(sizes) + (n - sum(sizes),)

    print(split_sizes(10000, (0.70, 0.15, 0.15)))    # (7000, 1500, 1500)
    print(split_sizes(1234, (0.8, 0.2)))             # (987, 247)

    p = 0.25                                          # dropout rate
    print(1 - p, 512 * (1 - p), Fraction(1) / Fraction(3, 4))   # 0.75 384.0 4/3

    w, preds = [0.5, 0.3, 0.2], [0.8, 0.6, 0.9]
    print(round(sum(wi * pi for wi, pi in zip(w, preds)), 4))   # 0.76

    print((35 - 20) / (60 - 20))                      # 0.375  (min-max scaling)
    smoothed = lambda count, total: (count + 1) / (total + 2)
    print(round(smoothed(6, 40), 4), round(smoothed(0, 60), 4)) # 0.1667 0.0161

    for bits in (32, 16, 8, 4):                       # 7e9 parameters
        print(bits, 7e9 * bits / 8 / 1e9, "GB")      # 28.0 14.0 7.0 3.5

### Lab exercises

1.  **(Basic)** Write `simplify(a, b)` using Euclid’s algorithm only (no `math.gcd`). The denominator of the result must be positive, and `b = 0` must raise `ZeroDivisionError`. Check your function against `Fraction` for many pairs.

2.  **(Applied)** Write `decimal_expansion(a, b)` that returns the integer part, the non-repeating digits, and the repeating digits of $`\frac{a}{b}`$. Use it to find the length of the repeating block of $`\frac{1}{n}`$ for $`n = 2, \dots, 30`$. Which $`n`$ give the longest blocks?

3.  **(Applied)** Write `repeating_to_fraction(non_repeating, repeating)` and check that it inverts your function from L2 for all fractions with numerator and denominator below $`40`$.

4.  **(Applied)** Write `percent_change(old, new)` and `net_change(changes)`. Show numerically that a $`10\%`$ rise followed by a $`10\%`$ fall is a net loss of $`1\%`$.

5.  **(Coding)** Write `metrics(tp, fp, fn, tn)` that never raises `ZeroDivisionError`. Decide what to return for precision when the model predicts no positives at all, and justify your choice in a comment.

6.  **(Challenge)** Write `is_terminating(a, b, base)` that decides whether $`\frac{a}{b}`$ has a terminating expansion in a given base, using the prime factors of the base. Verify with $`\texttt{base}=10`$ and $`\texttt{base}=2`$, and then confirm that for $`n = 1, \dots, 64`$ the fraction $`\frac{1}{n}`$ is stored exactly as a `float` precisely when your function says it terminates in base $`2`$.

## Common Mistakes to Avoid

1.  **Adding numerators and denominators.** $`\frac{1}{4} + \frac{1}{6} = \frac{5}{12}`$, not $`\frac{2}{10}`$.

2.  **Averaging rates from groups of different sizes.** Pool the counts (micro average) or state clearly that you are using a macro average.

3.  **Confusing percent with percentage points.** A rise from $`80\%`$ to $`86\%`$ is $`6`$ percentage points, or $`7.5\%`$ in relative terms.

4.  **Adding successive percent changes.** A $`50\%`$ rise followed by a $`50\%`$ fall is a $`25\%`$ net fall.

5.  **Using the wrong base for a percent change.** The reference is always the old value.

6.  **Rounding too early.** Round at the end, not in the middle of a calculation.

7.  **Comparing floating-point numbers with $`==`$.** Use a relative and an absolute tolerance.

8.  **Mixing the scales $`0`$–$`1`$ and $`0`$–$`100`$.** Keep rates as decimals in code and convert only for display.

9.  **Trusting accuracy on imbalanced data.** Compare with the always-majority baseline and report precision and recall.

10. **Treating a model’s score as a calibrated probability.** A number between $`0`$ and $`1`$ is not automatically a probability of being right.

## Summary

Fractions, decimals, and percents are three notations for parts of a whole. Fractions are exact and reveal structure: we can simplify them with the greatest common divisor, compare them by cross-multiplication, and add, subtract, multiply, and divide them using common denominators and reciprocals. Decimals are fractions with denominators that are powers of ten; they either terminate or repeat, and a fraction terminates exactly when its denominator contains no prime factor other than $`2`$ and $`5`$. Computers use the binary analogue of this rule, which is why $`0.1`$ cannot be stored exactly and why numerical comparisons need a tolerance. Percents are fractions per hundred, and percent changes are relative to the old value, so successive changes multiply rather than add and percentage points must be distinguished from percent.

In AI these ideas appear in evaluation metrics and their pitfalls (imbalanced classes, micro versus macro averages), in data splits, dropout, ensembles, feature scaling, smoothing, and quantization. Keeping rates as decimals in code, converting to percents only for presentation, and stating precisely what a percent refers to will prevent many errors.

The next chapter develops the closely related idea of ratios and proportions.

### Key terms

fraction, numerator, denominator; proper fraction, improper fraction, mixed number; equivalent fractions, lowest terms, greatest common divisor, least common multiple, reciprocal; micro average, macro average; decimal, place value, terminating decimal, repeating decimal; rounding, significant figures, round half to even; floating point, tolerance (absolute, relative); percent, percent change, percentage point; confusion matrix, accuracy, precision, recall, F1, specificity; stratified split, dropout, min–max scaling, Laplace smoothing, quantization, calibration.

## Exercises

1.  Simplify $`\frac{18}{24}`$, $`\frac{45}{60}`$, and $`\frac{84}{36}`$.

2.  Use Euclid’s algorithm to find $`\gcd(252, 105)`$ and simplify $`\frac{252}{105}`$.

3.  Compare using cross-multiplication: $`\frac{5}{9}`$ and $`\frac{4}{7}`$; $`\frac{7}{12}`$ and $`\frac{5}{8}`$.

4.  Compute $`\frac{2}{3} + \frac{3}{4}`$ and write the result as a mixed number.

5.  Compute $`\frac{5}{6} - \frac{3}{8}`$.

6.  Compute $`\frac{3}{5} \times \frac{10}{9}`$.

7.  Compute $`\frac{5}{8} \div \frac{15}{16}`$.

8.  Compute $`2\frac{1}{2} \times 1\frac{1}{3}`$ and give the result as a mixed number.

9.  Convert to decimals: $`\frac{7}{8}`$, $`\frac{5}{6}`$, $`\frac{9}{20}`$, $`\frac{4}{11}`$. Which terminate?

10. Without dividing, decide which of $`\frac{7}{16}`$, $`\frac{11}{30}`$, $`\frac{13}{50}`$, $`\frac{9}{14}`$ have terminating decimal expansions.

11. Write $`0.\overline{45}`$ and $`0.08\overline{3}`$ as fractions in lowest terms.

12. Round $`3.14159`$ to two decimal places and to three significant figures; round $`0.004567`$ to two significant figures. What do `round(0.5)`, `round(1.5)`, and `round(2.5)` return in Python, and why?

13. Which of $`0.5`$, $`0.375`$, $`0.2`$, and $`0.0625`$ can be stored exactly in binary floating point? Explain.

14. Why does `math.isclose(1e-12, 0.0)` return `False`? How can you fix it?

15. Convert: $`\frac{3}{8}`$ to a percent; $`0.045`$ to a percent; $`125\%`$ to a decimal and a fraction; $`0.5\%`$ to a decimal.

16. Find $`15\%`$ of $`240`$. What percent is $`18`$ of $`72`$? A price is $`60`$ after a $`20\%`$ increase; what was the original price?

17. A loss goes from $`0.50`$ to $`0.44`$: what is the percent change? Accuracy goes from $`80\%`$ to $`86\%`$: give the change in percentage points and in percent.

18. A quantity rises by $`50\%`$ and then falls by $`50\%`$. What is the net change? What rise is needed to recover from a $`20\%`$ drop?

19. A learning rate of $`0.01`$ is reduced by $`10\%`$ at each epoch (multiplied by $`0.9`$). What is its value after $`4`$ epochs?

20. A classifier is tested on $`200`$ cases with $`TP = 30`$, $`FP = 20`$, $`FN = 10`$, $`TN = 140`$. Compute accuracy, precision, recall, F1, and specificity, and the accuracy of the always-negative baseline.

21. Model A classifies $`45`$ of $`50`$ test images correctly, and model B classifies $`180`$ of $`250`$. Compute each accuracy, the macro average, and the pooled (micro) accuracy.

22. Split $`2500`$ examples $`70/20/10`$ into training, validation, and test sets. For $`1001`$ examples and an $`80/20`$ split, how many examples go into each set if the training set is rounded down?

23. A layer has $`250`$ units and dropout rate $`0.4`$. What is the keep probability, the expected number of active units, and the scale factor $`\frac{1}{1-p}`$ as a fraction?

24. An ensemble has weights $`0.2`$, $`0.5`$, $`0.3`$ and the models predict probabilities $`0.9`$, $`0.4`$, $`0.7`$. Check that the weights sum to $`1`$ and compute the combined prediction.

25. The word “prize” appears in $`6`$ of $`40`$ spam messages and in $`0`$ of $`60`$ non-spam messages. Give the raw estimates and the add-one smoothed estimates $`\frac{\text{count}+1}{\text{total}+2}`$ for both classes.

26. Incomes in a dataset range from $`20{,}000`$ to $`120{,}000`$. Apply min–max scaling to $`45{,}000`$ and to $`120{,}000`$.

27. A model with $`13 \times 10^9`$ parameters is stored in float16 ($`2`$ bytes per parameter). How much memory is this? What are the memory use and the percent reduction relative to float16 if the weights are stored in $`8`$ bits and in $`4`$ bits?

28. **Challenge.** Let $`\frac{a}{b} \le \frac{c}{d}`$ with $`b, d > 0`$. Prove that
    ``` math
    \frac{a}{b} \le \frac{a + c}{b + d} \le \frac{c}{d}.
    ```
    Explain what this says about the pooled accuracy of two models.

### Answers to exercises

1.  $`\frac{18}{24} = \frac{3}{4}`$; $`\frac{45}{60} = \frac{3}{4}`$; $`\frac{84}{36} = \frac{7}{3}`$ (the GCD is $`12`$).

2.  $`252 = 2 \cdot 105 + 42`$, $`105 = 2 \cdot 42 + 21`$, $`42 = 2 \cdot 21 + 0`$, so $`\gcd = 21`$ and $`\frac{252}{105} = \frac{12}{5}`$.

3.  $`5 \cdot 7 = 35 < 36 = 4 \cdot 9`$, so $`\frac{5}{9} < \frac{4}{7}`$. $`7 \cdot 8 = 56 < 60 = 5 \cdot 12`$, so $`\frac{7}{12} < \frac{5}{8}`$.

4.  $`\frac{8}{12} + \frac{9}{12} = \frac{17}{12} = 1\frac{5}{12}`$.

5.  $`\frac{20}{24} - \frac{9}{24} = \frac{11}{24}`$.

6.  $`\frac{30}{45} = \frac{2}{3}`$.

7.  $`\frac{5}{8} \times \frac{16}{15} = \frac{80}{120} = \frac{2}{3}`$.

8.  $`\frac{5}{2} \times \frac{4}{3} = \frac{20}{6} = \frac{10}{3} = 3\frac{1}{3}`$.

9.  $`\frac{7}{8} = 0.875`$ (terminates), $`\frac{5}{6} = 0.8\overline{3}`$, $`\frac{9}{20} = 0.45`$ (terminates), $`\frac{4}{11} = 0.\overline{36}`$.

10. $`\frac{7}{16}`$ ($`16 = 2^4`$) and $`\frac{13}{50}`$ ($`50 = 2 \cdot 5^2`$) terminate. $`\frac{11}{30}`$ ($`30`$ has the factor $`3`$) and $`\frac{9}{14}`$ ($`14`$ has the factor $`7`$) do not.

11. With $`x = 0.4545\ldots`$: $`100x - x = 45`$, so $`x = \frac{45}{99} = \frac{5}{11}`$. With $`x = 0.08333\ldots`$: $`1000x - 100x = 75`$, so $`x = \frac{75}{900} = \frac{1}{12}`$.

12. $`3.14`$; $`3.14`$ (three significant figures); $`0.0046`$. Python returns $`0`$, $`2`$, $`2`$, because it rounds halves to the nearest even integer (round half to even), which avoids a systematic upward bias.

13. $`0.5 = \frac{1}{2}`$, $`0.375 = \frac{3}{8}`$, and $`0.0625 = \frac{1}{16}`$ have denominators that are powers of $`2`$ and are exact. $`0.2 = \frac{1}{5}`$ is not exact because of the factor $`5`$.

14. A relative tolerance compares the difference with the size of the numbers, and nothing is close to $`0`$ in relative terms. Add an absolute tolerance, for example `math.isclose(1e-12, 0.0, abs_tol=1e-9)`, which returns `True`.

15. $`\frac{3}{8} = 37.5\%`$; $`0.045 = 4.5\%`$; $`125\% = 1.25 = \frac{5}{4}`$; $`0.5\% = 0.005`$.

16. $`0.15 \cdot 240 = 36`$; $`\frac{18}{72} = 25\%`$; $`\frac{60}{1.2} = 50`$.

17. $`\frac{0.44 - 0.50}{0.50} = -12\%`$. Accuracy: $`+6`$ percentage points, and $`\frac{6}{80} = +7.5\%`$ in relative terms.

18. $`1.5 \times 0.5 = 0.75`$, a net fall of $`25\%`$. After a $`20\%`$ drop the value is $`0.8`$ of the original, and $`\frac{1}{0.8} = 1.25`$, so a $`25\%`$ rise is needed.

19. $`0.01 \times 0.9^4 = 0.01 \times 0.6561 = 0.006561`$.

20. Accuracy $`= \frac{170}{200} = 85\%`$; precision $`= \frac{30}{50} = 60\%`$; recall $`= \frac{30}{40} = 75\%`$; F1 $`= \frac{60}{60 + 20 + 10} = \frac{60}{90} \approx 66.7\%`$; specificity $`= \frac{140}{160} = 87.5\%`$. There are $`40`$ positives, so the always-negative baseline has accuracy $`\frac{160}{200} = 80\%`$.

21. A: $`\frac{45}{50} = 90\%`$; B: $`\frac{180}{250} = 72\%`$; macro average $`= \frac{90 + 72}{2} = 81\%`$; pooled accuracy $`= \frac{45 + 180}{50 + 250} = \frac{225}{300} = 75\%`$.

22. $`0.7 \cdot 2500 = 1750`$, $`0.2 \cdot 2500 = 500`$, $`0.1 \cdot 2500 = 250`$. For $`1001`$ examples, $`0.8 \cdot 1001 = 800.8`$, so the training set has $`800`$ and the validation set has $`201`$ examples.

23. Keep probability $`1 - 0.4 = 0.6`$; expected active units $`250 \cdot 0.6 = 150`$; scale factor $`\frac{1}{0.6} = \frac{5}{3} \approx 1.67`$.

24. $`0.2 + 0.5 + 0.3 = 1`$. Combined $`= 0.2 \cdot 0.9 + 0.5 \cdot 0.4 + 0.3 \cdot 0.7 = 0.18 + 0.20 + 0.21 = 0.59`$.

25. Raw: spam $`\frac{6}{40} = 15\%`$, non-spam $`\frac{0}{60} = 0\%`$. Smoothed: spam $`\frac{7}{42} = \frac{1}{6} \approx 16.7\%`$; non-spam $`\frac{1}{62} \approx 1.6\%`$.

26. $`\frac{45{,}000 - 20{,}000}{100{,}000} = 0.25`$ (that is, $`25\%`$ of the range), and $`\frac{120{,}000 - 20{,}000}{100{,}000} = 1`$.

27. float16: $`13 \times 10^9 \times 2 = 26 \times 10^9`$ bytes $`= 26`$ GB. At $`8`$ bits ($`1`$ byte): $`13`$ GB, which is $`50\%`$ of the float16 memory, a $`50\%`$ reduction. At $`4`$ bits ($`0.5`$ byte): $`6.5`$ GB, which is $`25\%`$ of the float16 memory, a $`75\%`$ reduction.

28. Since $`b, d, b + d > 0`$ we may cross-multiply. The left inequality $`\frac{a}{b} \le \frac{a + c}{b + d}`$ is equivalent to $`a(b + d) \le b(a + c)`$, that is $`ab + ad \le ab + bc`$, that is $`ad \le bc`$, which is exactly the hypothesis $`\frac{a}{b} \le \frac{c}{d}`$. The right inequality $`\frac{a + c}{b + d} \le \frac{c}{d}`$ is equivalent to $`d(a + c) \le c(b + d)`$, that is $`ad + cd \le bc + cd`$, again $`ad \le bc`$. Interpretation: if $`a`$ and $`c`$ are the numbers of correct predictions and $`b`$ and $`d`$ the numbers of test cases, the pooled accuracy always lies between the two individual accuracies, as in $`\frac{98}{110}`$ between $`0.8`$ and $`0.9`$.

## References

- Goodfellow, I., Bengio, Y., and Courville, A. (2016). *Deep Learning*. MIT Press.

- Larson, R., and Hostetler, R. P. (2013). *Precalculus with Limits*. Cengage Learning.

- Smith, R. T. (2017). *Mathematics: Its Power and Utility*. Cengage Learning.

- Goldberg, D. (1991). What every computer scientist should know about floating-point arithmetic. *ACM Computing Surveys*, 23(1), 5–48.

- Manning, C. D., Raghavan, P., and Schütze, H. (2008). *Introduction to Information Retrieval*. Cambridge University Press.

- Python Software Foundation. *The Python Standard Library: fractions, decimal, math*. <https://docs.python.org/3/library/>

- Siadati, S. (2021). *Mathematical and statistical foundations of AI*. https://doi.org/10.5281/zenodo.15713364

# Ratios and Proportions

## Introduction

A **ratio** compares two quantities: $`3`$ cats for every $`2`$ dogs, $`1`$ defective part for every $`4`$ parts, $`25`$ images processed per second. A **proportion** says that two ratios are equal, and it lets us scale a relationship up or down: if $`3`$ cats come with $`2`$ dogs, then $`30`$ cats come with $`20`$ dogs. Almost every comparison you make in data science is a ratio in disguise. Accuracy compares correct predictions with all predictions, a learning-rate schedule compares a new rate with an old one, an image is resized by a ratio, and a fairness audit compares how often two groups receive a favorable decision.

Chapter 3 introduced fractions and percents as parts of a whole. Ratios are broader: they can compare a part with another part (positives to negatives), a part with the whole (positives to all samples), or two different kinds of quantity (images per second). Being clear about *which* comparison is meant is the single most important habit of this chapter.

### Why start here?

Misread ratios cause real mistakes. A ratio of $`1:4`$ between defective and good parts is *not* the same as $`1`$ defective part in every $`4`$, and confusing the two changes a $`20\%`$ defect rate into $`25\%`$. Reporting that one group is approved “$`1.75`$ times as often” when the right comparison gives $`0.57`$ turns a fairness warning upside down. Treating everything as proportional leads people to expect that doubling the data doubles the accuracy. This chapter shows how to read, simplify, scale, and combine ratios, and where proportional reasoning stops working.

### What you will learn

By the end of this chapter you should be able to:

- distinguish part-to-part ratios, part-to-whole ratios, and rates, and convert among ratios, fractions, and percents;

- simplify ratios (including those with three terms, decimals, or fractions), find equivalent ratios, and combine ratios that share a term;

- solve proportions by cross-multiplication, recognize direct and inverse proportion, and divide a quantity in a given ratio;

- use ratios for image scaling, unit conversion, and throughput calculations;

- convert between probabilities and odds, and use odds to update a belief with a likelihood ratio;

- apply ratios in AI: class imbalance and class weights, stratified splits, feature scaling, learning-rate scaling, compression, signal-to-noise ratios, and fairness audits, and know when proportional reasoning fails.

### How to read this chapter

The conventions are the same as before: blue boxes for definitions, gray boxes for worked examples, green boxes for AI connections, and red boxes for pitfalls. Try each example before reading the solution. A few short Python snippets appear in the text, and exercises with complete answers close the chapter.

## Understanding Ratios

### Three kinds of comparison

A **ratio** of two quantities $`a`$ and $`b`$ is written $`a:b`$ (read “$`a`$ to $`b`$”) or as the fraction $`\frac{a}{b}`$. The order matters: the ratio of cats to dogs is $`3:2`$, and the ratio of dogs to cats is $`2:3`$. In practice we meet three kinds.

- A **part-to-part** ratio compares two groups inside a whole: $`60`$ cats to $`40`$ dogs is $`60:40 = 3:2`$.

- A **part-to-whole** ratio compares one group with the entire collection: cats to all images is $`60:100 = 3:5`$. This is a fraction (here $`\frac{3}{5} = 60\%`$) and is what we call a proportion or rate of occurrence.

- A **rate** compares two quantities with different units: $`12{,}000`$ images in $`8`$ minutes. A rate divided out to “per one” of the second quantity is a **unit rate**: $`\frac{12{,}000}{8} = 1500`$ images per minute.

A convenient picture for a ratio is a **tape diagram**: equal blocks, with each quantity drawn as a number of blocks (Figure <a href="#fig:tape" data-reference-type="ref" data-reference="fig:tape">4.1</a>).

<figure id="fig:tape" data-latex-placement="H">
<p>*[Figure omitted in the Markdown version; see the PDF.]*</p>
<figcaption>A tape diagram for the ratio of cats to dogs, <span class="math inline">3 : 2</span>. Each block stands for the same number of images, for example <span class="math inline">20</span>.</figcaption>
</figure>

> **Common Pitfall: Part-to-part is not part-to-whole**
>
> If the ratio of defective to good parts is $`1:4`$, then $`1`$ part in $`1 + 4 = 5`$ is defective, which is $`20\%`$, not $`25\%`$. To go from a part-to-part ratio $`a:b`$ to part-to-whole fractions, divide by the *total* $`a + b`$.

### Simplifying ratios

A ratio is simplified by dividing every term by their greatest common divisor, exactly as for fractions. Using the GCD of Chapter 3, $`20:30`$ becomes $`2:3`$ after dividing by $`10`$, and $`45:60:75`$ becomes $`3:4:5`$ after dividing by $`15`$. Ratios can have more than two terms; the sizes of three groups, for instance, are naturally compared as $`a:b:c`$.

If a ratio contains decimals or fractions, first clear them by multiplying all terms by a suitable number:
``` math
0.6 : 1.5 = 6 : 15 = 2 : 5, \qquad \frac{2}{3} : \frac{5}{6} = \frac{4}{6} : \frac{5}{6} = 4 : 5 .
```
A ratio is sometimes normalized to have $`1`$ as one of its terms, a **unit ratio**: $`3:2 = 1.5:1`$. Unit ratios make comparison easy, since only one number remains.

> **Example: Reading a ratio correctly**
>
> In a feature-selection experiment, $`120`$ candidate features were considered and $`60`$ were kept. The ratio of all features to kept features is $`120:60 = 2:1`$, so the original set is twice as large as the selected one. The ratio of removed features to kept features is $`60:60 = 1:1`$: for every feature kept, exactly one was removed. Both statements are true, and they describe different comparisons. It is not correct to say that two features were removed for every one kept.

> **Example: User preferences**
>
> Of $`150`$ users, $`90`$ prefer action movies. The ratio of action fans to all users is $`90:150 = 3:5`$, so $`3`$ of every $`5`$ users prefer action. The ratio of action fans to the others is $`90:60 = 3:2`$. Notice that $`3:5`$ is part-to-whole while $`3:2`$ is part-to-part.

### Equivalent ratios and scaling

Two ratios are **equivalent** if they simplify to the same ratio, which means $`a:b`$ and $`c:d`$ satisfy $`ad = bc`$. Multiplying or dividing all terms by the same nonzero number gives an equivalent ratio. A **ratio table** lists several equivalent ratios side by side:

<div id="tab:ratiotable">

|      |       |       |        |         |
|:-----|:-----:|:-----:|:------:|:-------:|
| cats | $`3`$ | $`6`$ | $`30`$ | $`300`$ |
| dogs | $`2`$ | $`4`$ | $`20`$ | $`200`$ |

A ratio table: every column is equivalent to $`3:2`$.

</div>

Equivalent ratios explain why the same split can be realized with any dataset size: a $`2:1`$ division into training and test data can be $`100:50`$ or $`200:100`$ or $`20{,}000:10{,}000`$.

> **AI Connection: Scaling a vector preserves ratios, shifting does not**
>
> Dividing every entry of the vector $`(5, 10, 20)`$ by $`5`$ gives $`(1, 2, 4)`$, and the ratios $`5:10:20 = 1:2:4`$ are unchanged. But min–max scaling, which first *subtracts* the minimum, gives $`\frac{x - 5}{15} = (0, \frac{1}{3}, 1)`$, and the ratios between the entries are lost (the new entries are in the ratio $`0:1:3`$). Rescaling by a multiplication preserves ratios; subtracting a constant does not. This matters when ratios between feature values carry meaning, as with counts, prices, or concentrations.

### Comparing and combining ratios

To compare two ratios, compare the fractions $`\frac{a}{b}`$ and $`\frac{c}{d}`$ by cross-multiplication, as in Chapter 3. Ratios that share a term can be **combined**. If $`A:B = 2:3`$ and $`B:C = 4:5`$, the middle term appears with different values ($`3`$ and $`4`$), so we rescale each ratio until the shared term agrees. The least common multiple of $`3`$ and $`4`$ is $`12`$:
``` math
A:B = 2:3 = 8:12, \qquad B:C = 4:5 = 12:15, \qquad\text{so}\qquad A:B:C = 8:12:15.
```
Now any pair can be read off: $`A:C = 8:15`$.

### Rates and unit rates

A rate compares different units, and the unit rate tells you “how much per one”. A pipeline that processes $`12{,}000`$ images in $`8`$ minutes ($`480`$ seconds) has a throughput of $`\frac{12{,}000}{480} = 25`$ images per second. At that rate, $`45{,}000`$ images take $`\frac{45{,}000}{25} = 1800`$ seconds, or $`30`$ minutes. Rates let us compare systems fairly: a model that takes $`2`$ seconds for $`30`$ images is slower ($`15`$ images per second) than the pipeline above, even though $`2`$ seconds sounds short. Always compare rates in the same units.

### Ratios, fractions, and percents

The three notations of Chapter 3 and the ratio notation are interchangeable once we are clear about the whole. For a part-to-part ratio $`a:b`$,
``` math
\text{first part} = \frac{a}{a + b}, \qquad \text{second part} = \frac{b}{a + b}.
```
A minority class in the ratio $`1:3`$ to the majority is $`\frac{1}{4} = 25\%`$ of the data, and the majority is $`\frac{3}{4} = 75\%`$. Going the other way, if $`20\%`$ of the data is positive, the part-to-part ratio of positives to negatives is $`20:80 = 1:4`$.

### Odds and probability

In probability and in machine learning the part-to-part ratio has its own name. The **odds** of an event are the ratio of the probability that it happens to the probability that it does not:
``` math
\text{odds} = \frac{p}{1 - p}, \qquad p = \frac{\text{odds}}{1 + \text{odds}}.
```
If $`p = 0.8`$ the odds are $`\frac{0.8}{0.2} = 4`$, written $`4:1`$ (“four to one”). If the odds are $`3:2`$ then $`p = \frac{3}{3 + 2} = 0.6`$. The **log-odds**, or **logit**, is $`\ln\!\left(\frac{p}{1-p}\right)`$. It maps a probability in $`(0, 1)`$ to any real number: $`p = 0.5`$ gives $`0`$, $`p > 0.5`$ gives a positive value, and $`p < 0.5`$ gives a negative one (Figure <a href="#fig:logit" data-reference-type="ref" data-reference="fig:logit">4.2</a>). The logit is the inverse of the sigmoid function of Chapter 1, which is why logistic regression and the last layer of many classifiers are written in terms of log-odds.

<figure id="fig:logit" data-latex-placement="H">
<p>*[Figure omitted in the Markdown version; see the PDF.]*</p>
<figcaption>The logit function turns a probability into log-odds. It is the inverse of the sigmoid function.</figcaption>
</figure>

<div id="tab:odds">

| **Probability** $`p`$ | **Odds**  | **As a ratio** | **Log-odds** |
|:---------------------:|:---------:|:--------------:|:------------:|
|       $`0.10`$        | $`0.111`$ |    $`1:9`$     |  $`-2.20`$   |
|       $`0.20`$        | $`0.25`$  |    $`1:4`$     |  $`-1.39`$   |
|       $`0.50`$        |   $`1`$   |    $`1:1`$     |    $`0`$     |
|       $`0.80`$        |   $`4`$   |    $`4:1`$     |   $`1.39`$   |
|       $`0.90`$        |   $`9`$   |    $`9:1`$     |   $`2.20`$   |
|       $`0.99`$        |  $`99`$   |    $`99:1`$    |   $`4.60`$   |

Probabilities, odds, and log-odds.

</div>

In Python the conversion takes two lines:

    import math

    p = 0.8
    odds = p / (1 - p)
    print(round(odds, 6), round(math.log(odds), 3))   # 4.0 1.386

##### Updating odds with a likelihood ratio.

Odds have a remarkable property that probabilities lack: new evidence multiplies them. If a test has **sensitivity** $`0.9`$ (it flags $`90\%`$ of true cases) and **specificity** $`0.95`$ (it clears $`95\%`$ of non-cases), the **likelihood ratio** of a positive result is
``` math
\text{LR}^{+} = \frac{\text{sensitivity}}{1 - \text{specificity}} = \frac{0.9}{0.05} = 18,
```
and the rule is
``` math
\text{posterior odds} = \text{prior odds} \times \text{LR}^{+}.
```

> **Example: A screening test for a rare condition**
>
> Suppose $`1\%`$ of cases are positive, so the prior odds are $`1:99`$. After a positive test the posterior odds are $`\frac{1}{99} \times 18 = \frac{18}{99} = \frac{2}{11}`$, that is $`18:99`$. Converting back, the probability that a flagged case is truly positive is $`\frac{18}{18 + 99} = \frac{18}{117} \approx 15.4\%`$. Even a good test leaves most flagged cases negative when the condition is rare, because the prior ratio is so lopsided.

> **AI Connection: The base rate matters**
>
> This is the “base-rate” effect behind the many alarms of a rare-event detector, such as fraud or disease screening: precision is low when positives are rare, however accurate the classifier seems. Odds make the arithmetic transparent: the prior ratio, here $`1:99`$, is multiplied by the evidence, here $`18`$. We return to this idea in the probability chapters under the name Bayes’ theorem.

### Comparing two groups: difference, relative risk, and odds ratio

When two groups have different success rates there are three standard ways to compare them, and they answer different questions. Suppose an A/B test shows a new page design to $`100`$ visitors, of whom $`30`$ convert, and the old design to $`100`$ visitors, of whom $`20`$ convert.

- The **difference** of rates is $`0.30 - 0.20 = 0.10`$, or $`10`$ percentage points.

- The **relative risk** (or risk ratio) is the ratio of the rates: $`\frac{0.30}{0.20} = 1.5`$, so the new design converts $`1.5`$ times as often.

- The **odds ratio** is the ratio of the odds: $`\frac{30/70}{20/80} = \frac{0.4286}{0.25} \approx 1.71`$.

All three are correct; they differ in meaning. The odds ratio is larger than the relative risk here because converting is not rare. For rare events (small $`p`$) the odds $`\frac{p}{1-p}`$ are almost equal to $`p`$, and the two ratios nearly coincide. The odds ratio is the quantity that logistic regression reports: if a coefficient is $`\beta`$, then $`e^{\beta}`$ is the factor by which the odds are multiplied when the corresponding feature increases by one unit.

> **Common Pitfall: Odds are not probabilities**
>
> An odds ratio of $`1.71`$ does *not* mean the probability is $`1.71`$ times larger. Describing an odds ratio as a “risk ratio” overstates the effect when the event is common. Say which ratio you are quoting.

## Understanding Proportions

### Definition and cross-multiplication

A **proportion** is a statement that two ratios are equal:
``` math
\frac{a}{b} = \frac{c}{d}.
```
In a proportion $`a`$ and $`d`$ are the *extremes* and $`b`$ and $`c`$ the *means*, and the product of the extremes equals the product of the means:
``` math
\frac{a}{b} = \frac{c}{d} \iff ad = bc \qquad (b, d \neq 0).
```
This is **cross-multiplication**. It is the same test for equivalent fractions that we used in Chapter 3.

### Solving proportions

Solving a proportion means finding a missing term. Cross-multiply and divide.

> **Example: A missing term**
>
> Solve $`\frac{4}{5} = \frac{x}{10}`$. Cross-multiplying gives $`4 \cdot 10 = 5x`$, so $`40 = 5x`$ and $`x = 8`$. As a check, $`\frac{8}{10} = \frac{4}{5}`$.

> **Example: Expected correct predictions**
>
> A classifier gets $`80`$ of $`100`$ validation images right, an accuracy of $`\frac{4}{5}`$. If its accuracy on new data stays the same, how many of $`500`$ test images should it classify correctly? Solve $`\frac{80}{100} = \frac{x}{500}`$: $`x = \frac{80 \cdot 500}{100} = 400`$. The key assumption is stated in the “if”: the number of correct predictions is proportional to the number of test images only as long as the *rate* of success stays fixed.

### Direct and inverse proportion

Two quantities are in **direct proportion** if their ratio is constant: $`\frac{y}{x} = k`$, or $`y = kx`$. Doubling $`x`$ doubles $`y`$, and the graph is a straight line through the origin (Figure <a href="#fig:proportion" data-reference-type="ref" data-reference="fig:proportion">4.3</a>, left). The number $`k`$ is the **constant of proportionality**. If a pipeline handles $`25`$ images per second, then the number of images $`y`$ processed in $`t`$ seconds is $`y = 25t`$.

Two quantities are in **inverse proportion** if their product is constant: $`xy = k`$, or $`y = \frac{k}{x}`$. Doubling $`x`$ halves $`y`$, and the graph is a hyperbola (Figure <a href="#fig:proportion" data-reference-type="ref" data-reference="fig:proportion">4.3</a>, right). If a job needs $`k = 24`$ GPU-hours of work, then using $`x`$ GPUs takes $`y = \frac{24}{x}`$ hours: $`6`$ GPUs finish in $`4`$ hours and $`8`$ GPUs in $`3`$ hours.

<figure id="fig:proportion" data-latex-placement="H">
<p>*[Figure omitted in the Markdown version; see the PDF.]*</p>
<figcaption>Direct proportion (left) and inverse proportion (right).</figcaption>
</figure>

> **Example: Finding the constant**
>
> If $`y`$ is directly proportional to $`x`$ and $`y = 12`$ when $`x = 4`$, then $`k = \frac{12}{4} = 3`$, and for $`x = 10`$ we get $`y = 30`$. If $`y`$ is inversely proportional to $`x`$ and $`y = 4`$ when $`x = 6`$, then $`k = 24`$, and for $`x = 8`$ we get $`y = 3`$.

### Dividing a quantity in a given ratio

To split a quantity $`Q`$ in the ratio $`a:b:c`$, add the parts, find the value of one part, and multiply:
``` math
\text{one part} = \frac{Q}{a + b + c}, \qquad \text{shares} = a \cdot \text{one part},\; b \cdot \text{one part},\; c \cdot \text{one part}.
```
To divide $`1200`$ samples in the ratio $`3:1:1`$ there are $`5`$ parts of $`240`$ each, giving $`720`$, $`240`$, and $`240`$. A data engineer building a training corpus from three sources in the ratio $`6:3:1`$ for $`50`$ million documents takes $`\frac{50}{10} = 5`$ million per part, which gives $`30`$, $`15`$, and $`5`$ million documents. Ensemble weights are often specified this way: weights in the ratio $`5:3:2`$ become the fractions $`\frac{5}{10}, \frac{3}{10}, \frac{2}{10} = 0.5, 0.3, 0.2`$, which sum to $`1`$.

Both calculations are easy to automate:

    from math import gcd
    from functools import reduce

    def simplify_ratio(*terms):
        g = reduce(gcd, terms)
        return tuple(t // g for t in terms)

    def split_in_ratio(total, *parts):
        one = total / sum(parts)
        return [p * one for p in parts]

    print(simplify_ratio(45, 60, 75))              # (3, 4, 5)
    print(split_in_ratio(1200, 3, 1, 1))           # [720.0, 240.0, 240.0]
    print(split_in_ratio(50_000_000, 6, 3, 1))     # [30000000.0, 15000000.0, 5000000.0]

### Weighted averages and mixtures

When two groups are mixed in a given ratio, the overall rate is a **weighted average** of the group rates, with weights proportional to the group sizes. If groups of sizes in the ratio $`a:b`$ have rates $`r_1`$ and $`r_2`$, the pooled rate is
``` math
r = \frac{a\, r_1 + b\, r_2}{a + b},
```
which always lies between $`r_1`$ and $`r_2`$. This is the pooling formula of Chapter 3 with the sizes expressed as a ratio.

> **Example: Pooling accuracy and mixing noise**
>
> Two test sets are in the ratio $`3:2`$ and a model has accuracy $`90\%`$ on the first and $`70\%`$ on the second. The overall accuracy is $`\frac{3 \cdot 0.9 + 2 \cdot 0.7}{5} = \frac{4.1}{5} = 82\%`$, closer to $`90\%`$ because the first set is larger. In the same way, if a dataset mixes two sources in the ratio $`3:2`$ with label-noise rates of $`20\%`$ and $`50\%`$, the overall noise rate is $`\frac{3 \cdot 0.2 + 2 \cdot 0.5}{5} = \frac{1.6}{5} = 32\%`$. The same arithmetic describes mixing $`3`$ liters of a $`20\%`$ solution with $`2`$ liters of a $`50\%`$ solution.

### Scaling images and aspect ratio

The **aspect ratio** of an image is the ratio of its width to its height. A $`300 \times 200`$ image has aspect ratio $`300:200 = 3:2`$. To resize it to a width of $`150`$ while keeping the aspect ratio, solve
``` math
\frac{300}{200} = \frac{150}{x} \quad\Longrightarrow\quad 300x = 150 \cdot 200 \quad\Longrightarrow\quad x = 100,
```
so the new size is $`150 \times 100`$, which is still $`3:2`$. A $`1920 \times 1080`$ photo has aspect ratio $`16:9`$. Resized to width $`640`$, its height is $`640 \cdot \frac{9}{16} = 360`$.

Neural networks often need square inputs, such as $`224 \times 224`$. Squashing a $`16:9`$ image into a square distorts shapes. A common alternative is **letterboxing**: scale the image so that the longer side fits, then pad the shorter side. For the $`1920 \times 1080`$ image the width becomes $`224`$ and the height becomes $`224 \cdot \frac{1080}{1920} = 126`$, so we pad $`224 - 126 = 98`$ rows in total, $`49`$ above and $`49`$ below (Figure <a href="#fig:letterbox" data-reference-type="ref" data-reference="fig:letterbox">4.4</a>).

<figure id="fig:letterbox" data-latex-placement="H">
<p>*[Figure omitted in the Markdown version; see the PDF.]*</p>
<figcaption>Letterboxing a <span class="math inline">16 : 9</span> image into a square network input: the image keeps its aspect ratio, and the leftover rows are padded.</figcaption>
</figure>

### Unit conversion as multiplying by ratios

A conversion factor is a ratio equal to $`1`$, for example $`\frac{1000\ \text{ms}}{1\ \text{s}}`$ or $`\frac{10^9\ \text{bytes}}{1\ \text{GB}}`$. Multiplying by such ratios, and cancelling units as if they were numbers, converts a quantity without changing its value. This method is called **dimensional analysis**, and it also catches mistakes: if the units do not cancel to what you expect, the formula is wrong.

> **Example: Memory for a model**
>
> How much memory do the weights of a model with $`13 \times 10^9`$ parameters need at $`2`$ bytes per parameter?
> ``` math
> 13 \times 10^9\ \text{params} \times \frac{2\ \text{bytes}}{1\ \text{param}} \times \frac{1\ \text{GB}}{10^9\ \text{bytes}} = 26\ \text{GB}.
> ```
> The units “params” and “bytes” cancel, leaving GB.

> **Example: Cost of tokens**
>
> A hypothetical service charges $`\$2`$ per million tokens. For $`350{,}000`$ tokens the cost is $`350{,}000\ \text{tokens} \times \frac{\$2}{10^6\ \text{tokens}} = \$0.70`$.

### When proportional reasoning fails

Proportion is a model, and like every model it has a range of validity. Many relationships in AI are *not* proportional:

- **Accuracy and data size.** Doubling the training data does not double the accuracy, which is capped at $`100\%`$. Learning curves typically flatten, with diminishing returns.

- **Speed and hardware.** Using twice as many GPUs would halve the training time under perfect inverse proportion, but communication overhead means the real speed-up is smaller.

- **Counts versus rates.** The expected *number* of correct predictions is proportional to the size of the test set (for a fixed accuracy), but the *accuracy itself* is not.

- **Hyperparameter scaling rules.** Rules such as “multiply the learning rate by the same factor as the batch size” are heuristics, not laws of mathematics, and they hold only in some regimes.

Before you apply a proportion, ask whether the relationship really passes through the origin and stays straight over the range you care about.

## Ratios and Fairness

Ratios are the standard language of fairness audits. A model that makes a binary decision, such as approving a loan, has a **selection rate** for each group: the fraction of the group that receives the favorable decision. To compare two groups we can take either the *difference* or the *ratio* of their selection rates.

Suppose $`70\%`$ of applicants in group A and $`40\%`$ of applicants in group B are approved. The difference is $`30`$ percentage points. The ratio of B’s rate to A’s rate is
``` math
\frac{0.40}{0.70} \approx 0.57,
```
called the **disparate impact ratio**. A value of $`1`$ means equal selection rates, and values far below $`1`$ mean the disadvantaged group is selected much less often. A widely cited rule of thumb from US employment guidelines, the **four-fifths rule**, treats a ratio below $`0.8`$ as a sign of possible adverse impact. Here $`0.57 < 0.8`$, so the audit would raise a flag.

> **Common Pitfall: Choosing the wrong direction**
>
> The ratio $`\frac{70}{40} = 1.75`$ and the ratio $`\frac{40}{70} \approx 0.57`$ describe the same disparity, but only the second is the standard disparate impact ratio, because it puts the group that is disadvantaged in the numerator. Always state which group is in the numerator, and say whether you are reporting a ratio or a difference.

> **AI Connection: A flag is not a verdict**
>
> The four-fifths rule is a screening heuristic, not a legal or ethical conclusion. Selection rates may differ for reasons that need investigation, small groups give unreliable ratios, and different fairness criteria can conflict with each other. A ratio tells you where to look; it does not tell you what to decide.

## Applications in AI

### Class imbalance and class weights

The **imbalance ratio** of a dataset is the size of the majority class divided by the size of the minority class. A dataset with $`900`$ negative and $`100`$ positive samples has imbalance ratio $`900:100 = 9:1`$. A classifier trained on it can reach $`90\%`$ accuracy by always predicting “negative”, so the loss function must be told that the rare class matters. One standard remedy is to give each class a weight that is *inversely proportional* to its frequency:
``` math
w_c = \frac{N}{K\, n_c},
```
where $`N`$ is the total number of samples, $`K`$ the number of classes, and $`n_c`$ the number of samples in class $`c`$. For our dataset $`N = 1000`$ and $`K = 2`$, so $`w_{\text{neg}} = \frac{1000}{2 \cdot 900} \approx 0.556`$ and $`w_{\text{pos}} = \frac{1000}{2 \cdot 100} = 5`$. The weighted total of each class is then the same: $`900 \times 0.556 = 500`$ and $`100 \times 5 = 500`$.

    counts = [900, 100]
    N, K = sum(counts), len(counts)
    weights = [N / (K * n) for n in counts]
    print([round(w, 4) for w in weights])      # [0.5556, 5.0]

### Splits that keep the ratio: stratification

A **stratified** split divides each class separately so that every part of the split has the same class ratio as the whole. Take $`2000`$ samples with a class ratio of $`4:1`$, split $`75:25`$ into training and validation sets. The training set has $`1500`$ samples, in the ratio $`1200:300`$, and the validation set has $`500`$ samples in the ratio $`400:100`$. All three, the full set and both parts, have a class ratio of $`4:1`$. A random split without stratification would only match this ratio on average, and for a rare class the difference can be large.

### Resampling to change a ratio

Instead of (or in addition to) class weights, one can change the class ratio of the training data itself. Starting from $`900`$ negative and $`100`$ positive samples ($`9:1`$), there are three basic options.

- **Undersampling** the majority class to $`100`$ samples gives a balanced $`100:100 = 1:1`$ set of $`200`$, but throws away $`800`$ negative samples, about $`89\%`$ of that class.

- **Oversampling** the minority class by repeating each positive sample $`9`$ times gives $`900:900 = 1:1`$, a set of $`1800`$. No information is lost, but the model sees duplicated examples and may overfit them.

- A **partial** adjustment, such as undersampling the majority class to $`200`$, gives $`200:100 = 2:1`$ and keeps more of the data.

Synthetic methods such as SMOTE (Chawla et al., 2002) create new minority samples by interpolating between existing ones instead of copying them. Whichever method is used, apply it *only to the training data*. The validation and test sets must keep the real class ratio, otherwise the reported precision and recall describe a world that does not exist.

### Learning rate and batch size

When the batch size is multiplied by a factor $`m`$, a popular heuristic multiplies the learning rate by the same factor (the *linear scaling rule*; Goyal et al., 2017). With a learning rate $`0.1`$ at batch size $`256`$, a batch size of $`1024`$ ($`m = 4`$) suggests $`0.1 \times 4 = 0.4`$. Another heuristic scales by $`\sqrt{m}`$, which gives $`0.1 \times 2 = 0.2`$. Which one works depends on the optimizer and the model, and the proportion is a starting point to be tested, not a theorem.

### Tokens per parameter

Large language models give a modern example of a ratio used for planning. Hoffmann et al. (2022) found that, for a fixed compute budget, model size and the number of training tokens should grow roughly in proportion, at about $`20`$ tokens per parameter. As a rule of thumb, a $`7 \times 10^9`$-parameter model would be trained on about $`7 \times 10^9 \times 20 = 1.4 \times 10^{11}`$ tokens, and a model with $`3 \times 10^9`$ parameters on $`6 \times 10^{10}`$ tokens. The number $`20`$ is an empirical guideline that depends on the setup, but the *idea*, a fixed ratio between data and model size, is a direct application of proportion.

### Compression ratios

A **compression ratio** compares the original size with the compressed size. Quantizing a model from $`32`$-bit to $`8`$-bit weights shrinks $`28`$ GB to $`7`$ GB, a compression ratio of $`28:7 = 4:1`$. Going to $`4`$ bits gives $`8:1`$. In percent terms, a $`4:1`$ ratio means the compressed model uses $`25\%`$ of the memory, a $`75\%`$ reduction (Chapter 3).

### Signal-to-noise ratio and decibels

The **signal-to-noise ratio** (SNR) compares the power of a signal with the power of the noise: $`\text{SNR} = \frac{P_{\text{signal}}}{P_{\text{noise}}}`$. Because such ratios span many orders of magnitude, they are often reported on a logarithmic scale in **decibels**:
``` math
\text{SNR}_{\text{dB}} = 10 \log_{10}\!\left(\frac{P_{\text{signal}}}{P_{\text{noise}}}\right).
```
A power ratio of $`100`$ is $`20`$ dB, a ratio of $`1000`$ is $`30`$ dB, and a ratio of $`2`$ is about $`3`$ dB. (For amplitudes rather than powers the factor $`10`$ becomes $`20`$.) Audio, speech, sensor, and image-quality metrics are all reported this way. Using the logarithm turns multiplication of ratios into addition of decibels, the same property we used in Chapter 2.

<div id="tab:db">

| **Power ratio** | **Decibels** |
|----------------:|-------------:|
|         $`0.5`$ |  $`-3.0`$ dB |
|           $`1`$ |     $`0`$ dB |
|           $`2`$ |   $`3.0`$ dB |
|          $`10`$ |    $`10`$ dB |
|         $`100`$ |    $`20`$ dB |
|        $`1000`$ |    $`30`$ dB |

Power ratios and decibels.

</div>

### Putting it together

<div id="tab:concepts4">

| **Concept** | **Mathematical idea** | **Where it appears in AI** |
|:---|:---|:---|
| Part-to-part ratio | $`a:b`$ | imbalance ratio, odds |
| Part-to-whole ratio | $`\frac{a}{a+b}`$ | class fractions, accuracy |
| Rate | quantity per unit | throughput, cost per token |
| Odds and log-odds | $`\frac{p}{1-p}`$, $`\ln\frac{p}{1-p}`$ | logistic regression, Bayesian updating |
| Proportion | $`\frac{a}{b} = \frac{c}{d}`$ | scaling a count, sample sizes |
| Direct and inverse proportion | $`y = kx`$, $`xy = k`$ | throughput, parallel speed-up |
| Splitting in a ratio | $`\frac{Q}{a+b+c}`$ | train/test splits, data mixtures, ensembles |
| Aspect ratio | width : height | resizing, letterboxing |
| Disparate impact ratio | $`\frac{\text{rate}_B}{\text{rate}_A}`$ | fairness audits |
| Decibels | $`10 \log_{10}(\text{ratio})`$ | signal-to-noise ratio |

Concepts of Chapter 4 and their roles in AI.

</div>

## Code Lab: Ratios and Proportions in Python

This lab turns the chapter into running code. You need Python 3.10 or newer and NumPy. The complete scripts (`lab1_ratios.py` to `lab4_imbalance_fairness.py`) and a Jupyter notebook are in the companion repository, in the folder `ch04_ratios_proportions/`. Predict each output before you run the code.

### Lab 1: Ratios

The function below simplifies a ratio with any number of terms, including decimals and fractions, by clearing denominators and dividing by the GCD.

    from fractions import Fraction
    from functools import reduce
    from math import gcd

    def lcm(a, b):
        return a * b // gcd(a, b)

    def simplify_ratio(*terms):
        fr = [Fraction(str(t)) for t in terms]       # 0.6 is read as 3/5
        scale = reduce(lcm, (f.denominator for f in fr))
        ints = [int(f * scale) for f in fr]
        g = reduce(gcd, ints)
        return tuple(i // g for i in ints)

    print(simplify_ratio(18, 24))                          # (3, 4)
    print(simplify_ratio(45, 60, 75))                      # (3, 4, 5)
    print(simplify_ratio(0.6, 1.5))                        # (2, 5)
    print(simplify_ratio(Fraction(2, 3), Fraction(5, 6)))  # (4, 5)

Next, converting a part-to-part ratio into fractions of the whole, combining two ratios that share a term, and splitting a quantity.

    def part_to_whole(*terms):
        total = sum(terms)
        return [Fraction(t, total) for t in terms]

    def combine_ratios(ab, bc):
        (a, b1), (b2, c) = ab, bc
        m = lcm(b1, b2)                      # make the shared term B agree
        return simplify_ratio(a * (m // b1), m, c * (m // b2))

    def split_in_ratio(total, *parts):
        one = total / sum(parts)
        return [p * one for p in parts]

    print(part_to_whole(1, 4))                  # [Fraction(1, 5), Fraction(4, 5)]
    print(combine_ratios((2, 3), (4, 5)))       # (8, 12, 15)
    print(split_in_ratio(1200, 3, 1, 1))        # [720.0, 240.0, 240.0]
    print(12_000 / (8 * 60))                    # 25.0 images per second

### Lab 2: Odds, log-odds, and updating beliefs

    import math

    def prob_to_odds(p):  return p / (1 - p)
    def odds_to_prob(o):  return o / (1 + o)
    def logit(p):         return math.log(p / (1 - p))
    def sigmoid(x):       return 1 / (1 + math.exp(-x))

    for p in (0.1, 0.2, 0.5, 0.8, 0.9, 0.99):
        print(p, round(prob_to_odds(p), 3), round(logit(p), 2))
    # 0.1 0.111 -2.2    0.2 0.25 -1.39    0.5 1.0 0.0
    # 0.8 4.0 1.39      0.9 9.0 2.2       0.99 99.0 4.6

    print(odds_to_prob(3 / 2))                      # 0.6
    print(round(sigmoid(logit(0.8)), 10))           # 0.8   (sigmoid inverts logit)

Now the screening-test example of Section 4.2: evidence multiplies the odds.

    def posterior_probability(prior, sensitivity, specificity):
        lr_positive = sensitivity / (1 - specificity)
        return odds_to_prob(prob_to_odds(prior) * lr_positive)

    print(round(posterior_probability(0.01, 0.9, 0.95), 4))    # 0.1538
    print(round(odds_to_prob(prob_to_odds(0.05) * 9), 4))      # 0.3214

Even a test with a likelihood ratio of $`18`$ leaves a flagged case only about $`15\%`$ likely to be truly positive when the condition affects $`1\%`$ of cases. Finally, the three ways of comparing two groups, and the weighted average.

    def compare_rates(sa, na, sb, nb):
        pa, pb = sa / na, sb / nb
        return {"difference": pa - pb, "relative_risk": pa / pb,
                "odds_ratio": prob_to_odds(pa) / prob_to_odds(pb)}

    print(compare_rates(30, 100, 20, 100))
    # {'difference': 0.1, 'relative_risk': 1.5, 'odds_ratio': 1.7142857...}

    def pooled_rate(sizes, rates):
        return sum(s * r for s, r in zip(sizes, rates)) / sum(sizes)

    print(pooled_rate([3, 2], [0.9, 0.7]))     # 0.82
    print(pooled_rate([3, 2], [0.2, 0.5]))     # 0.32

### Lab 3: Proportions and scaling

A small solver handles any proportion $`\frac{a}{b} = \frac{c}{d}`$ with one unknown, and a letterbox function reproduces the image example of the chapter.

    def solve_proportion(a=None, b=None, c=None, d=None):
        """Solve a/b = c/d for the one argument that is None."""
        if a is None: return b * c / d
        if b is None: return a * d / c
        if c is None: return a * d / b
        return b * c / a

    print(solve_proportion(a=4, b=5, d=10))       # 8.0
    print(solve_proportion(a=5, c=10, d=12))      # 6.0
    print(solve_proportion(a=80, b=100, d=500))   # 400.0

    def letterbox(width, height, target):
        scale = target / max(width, height)
        new_w, new_h = round(width * scale), round(height * scale)
        pad_h, pad_w = target - new_h, target - new_w
        return (new_w, new_h, pad_h // 2, pad_h - pad_h // 2,
                pad_w // 2, pad_w - pad_w // 2)

    print(letterbox(1920, 1080, 224))   # (224, 126, 49, 49, 0, 0)
    print(letterbox(1080, 1920, 224))   # (126, 224, 0, 0, 49, 49)

Direct and inverse proportion, units, the rules of thumb of Section 4.5, and decibels.

    print(24 / 6, 24 / 8)                  # 4.0 3.0  GPU-hours: inverse proportion
    print(13e9 * 2 / 1e9)                  # 26.0 GB
    print(350_000 * 2 / 1e6)               # 0.7      dollars

    print(0.1 * 1024 / 256)                # 0.4  linear scaling rule
    print(0.1 * math.sqrt(1024 / 256))     # 0.2  square-root rule
    print(7e9 * 20)                        # 1.4e+11 tokens at 20 per parameter

    for ratio in (0.5, 2, 10, 100, 1000):
        print(ratio, round(10 * math.log10(ratio), 2))
    # 0.5 -3.01   2 3.01   10 10.0   100 20.0   1000 30.0
    print(round(10 ** (13 / 10), 2))       # 19.95  (13 dB is about a factor of 20)

### Lab 4: Imbalance, resampling, and fairness

    def class_weights(counts):
        n, k = sum(counts), len(counts)
        return [n / (k * c) for c in counts]

    w = class_weights([900, 100])
    print([round(x, 4) for x in w])                    # [0.5556, 5.0]
    print([c * x for c, x in zip([900, 100], w)])      # [500.0, 500.0]

    def stratified_counts(counts, train_fraction):
        train = [round(c * train_fraction) for c in counts]
        return train, [c - t for c, t in zip(counts, train)]

    print(stratified_counts([1600, 400], 0.75))        # ([1200, 300], [400, 100])

Why stratify? A random split only matches the class ratio on average. We simulate $`1000`$ random $`20\%`$ validation sets drawn from $`1000`$ samples that contain $`5\%`$ positives, where exactly $`10`$ positives are expected:

    import numpy as np

    rng = np.random.default_rng(0)
    y = np.array([1] * 50 + [0] * 950)
    counts = [rng.permutation(y)[:200].sum() for _ in range(1000)]
    print(min(counts), max(counts), round(np.std(counts), 2))   # 3 21 2.73

Some random validation sets contain only $`3`$ positives and others $`21`$, which makes precision and recall noisy. A stratified split always gives exactly $`10`$. Last, a fairness audit using the disparate impact ratio.

    def disparate_impact(sel_a, tot_a, sel_b, tot_b, threshold=0.8):
        ra, rb = sel_a / tot_a, sel_b / tot_b
        low, high = min(ra, rb), max(ra, rb)
        ratio = low / high if high > 0 else 1.0
        return ratio, (high - low) * 100, ratio < threshold

    print(disparate_impact(45, 100, 120, 200))   # (0.75, 15.0, True)
    print(disparate_impact(40, 100, 70, 100))    # (0.571..., 30.0, True)

> **AI Connection: What the lab shows**
>
> A ratio is only meaningful together with the question it answers. The same counts give a defect rate of $`20\%`$ or $`25\%`$ depending on whether we divide by the whole or by the other part; the same A/B test gives a relative risk of $`1.5`$ and an odds ratio of $`1.71`$; and the same selection rates give a disparate impact ratio of $`0.75`$ or $`1.33`$ depending on which group is placed in the numerator. Always state the comparison, the order, and the direction. The four-fifths rule and the scaling rules of thumb are heuristics: they tell you where to look, not what to conclude.

### Lab exercises

1.  **(Basic)** Write `combine_ratios(ab, bc)` that combines $`A:B`$ and $`B:C`$ into $`A:B:C`$ in lowest terms. Test it with $`(2,3), (4,5)`$ and with $`(1,2), (2,3)`$.

2.  **(Applied)** Write `posterior_probability(prior, sensitivity, specificity)` using odds and the likelihood ratio. Plot the posterior probability as the prior varies from $`0.1\%`$ to $`50\%`$ for a test with sensitivity $`0.9`$ and specificity $`0.95`$. At which prior does a positive result make a case more likely than not?

3.  **(Applied)** Write `letterbox(width, height, target)` that returns the new size and the four paddings. Check that the sizes plus the paddings always add up to `target`, also for odd sizes such as a $`1000 \times 777`$ image.

4.  **(Applied)** Write `class_weights(counts)` and check that every class receives the same total weight. Try $`[5, 5]`$, $`[900, 100]`$, and $`[700, 200, 100]`$.

5.  **(Coding)** Write `stratified_counts(counts, train_fraction)` and verify that for every class the training and validation counts add up to the class total. How does the class ratio of the validation set compare with the original when the counts are small, say $`[7, 3]`$?

6.  **(Challenge)** Write `disparate_impact(…)` that returns the ratio of the lower selection rate to the higher one, the difference in percentage points, and the four-fifths flag. Decide what the ratio should be when nobody is selected in either group, and justify your choice in a comment. Then apply it to a small simulated loan dataset with several groups and report the group pair with the smallest ratio.

## Common Mistakes to Avoid

1.  **Confusing part-to-part with part-to-whole.** A ratio of $`1:4`$ between defective and good parts is a defect rate of $`\frac{1}{5} = 20\%`$, not $`25\%`$.

2.  **Reversing the order.** The ratio of cats to dogs is not the ratio of dogs to cats. State the order and the direction of the comparison.

3.  **Simplifying only one term.** Divide *all* terms by the same number.

4.  **Forgetting to equalize the shared term** when combining $`A:B`$ and $`B:C`$.

5.  **Mixing units in a rate.** Compare “images per second” with “images per second”, not with “images per minute”.

6.  **Assuming that everything is proportional.** Accuracy does not double when the data doubles. Check that the relationship is linear through the origin.

7.  **Reporting a ratio without saying which group is in the numerator,** especially in fairness audits.

8.  **Treating a rule of thumb as a law.** The four-fifths rule, the linear scaling rule, and “$`20`$ tokens per parameter” are guidelines with limits.

9.  **Ignoring the base rate.** A highly accurate test applied to a rare event still produces mostly false alarms.

## Summary

A ratio compares two quantities, and a proportion states that two ratios are equal. Ratios may be part-to-part, part-to-whole, or rates between different units, and each can be converted into a fraction or a percent once the whole is identified. Ratios are simplified with the greatest common divisor, scaled by multiplication, combined by matching a shared term, and compared by cross-multiplication. Proportions are solved by cross-multiplication and cover direct proportion ($`y = kx`$), inverse proportion ($`xy = k`$), division of a quantity in a given ratio, image scaling, and unit conversion by conversion factors. Odds, the ratio of the probability of an event to that of its complement, convert to probabilities and logarithms, and combine with a likelihood ratio by simple multiplication.

In AI these ideas appear in class imbalance and class weights, stratified splits, feature scaling, learning-rate and compute-budget heuristics, compression ratios, signal-to-noise ratios in decibels, and in fairness audits based on selection-rate ratios. The recurring lesson is to state exactly what is being compared and in which order, and to check that the assumption of proportionality holds before using it.

The next chapter introduces algebra: variables, expressions, and equations, which let us write relationships like these once and for all.

### Key terms

ratio, part-to-part, part-to-whole, rate, unit rate, unit ratio; tape diagram, ratio table; simplifying, equivalent ratios, combining ratios; proportion, means and extremes, cross-multiplication; direct proportion, inverse proportion, constant of proportionality; aspect ratio, letterboxing; conversion factor, dimensional analysis; odds, log-odds (logit), likelihood ratio; imbalance ratio, class weight, stratified split; selection rate, disparate impact ratio, four-fifths rule; compression ratio, signal-to-noise ratio, decibel.

## Exercises

1.  Simplify $`18:24`$, $`45:60:75`$, and $`0.6:1.5`$.

2.  Simplify $`\frac{2}{3} : \frac{5}{6}`$.

3.  A dataset has $`80`$ positive and $`20`$ negative samples. Give the ratio of positive to negative, the ratio of positive to total, and the imbalance ratio.

4.  The ratio of minority to majority samples is $`1:3`$. What fraction and what percent of the data is in each class?

5.  Given $`A:B = 2:3`$ and $`B:C = 4:5`$, find $`A:B:C`$ and then $`A:C`$.

6.  Solve for $`x`$: $`\frac{5}{x} = \frac{10}{12}`$ and $`\frac{x}{9} = \frac{14}{21}`$.

7.  Are the ratios $`6:9`$ and $`14:21`$ equivalent? Use cross-multiplication.

8.  Divide $`1200`$ samples in the ratio $`3:1:1`$.

9.  Divide $`360`$ images in the ratio $`5:3:1`$.

10. Resize a $`1920 \times 1080`$ image to width $`640`$, and a $`4000 \times 3000`$ image to height $`600`$, keeping the aspect ratio. What are the new sizes?

11. A $`1920 \times 1080`$ image is letterboxed into a $`224 \times 224`$ input. What are the dimensions of the resized image and how many padding rows are added at the top and at the bottom?

12. Convert: probability $`0.8`$ to odds and log-odds; odds $`3:2`$ to probability; probability $`0.2`$ to odds.

13. The prior probability of an event is $`5\%`$ and a test has likelihood ratio $`9`$ for a positive result. Find the prior odds, the posterior odds, and the posterior probability.

14. If $`y`$ is directly proportional to $`x`$ and $`y = 12`$ when $`x = 4`$, find $`y`$ when $`x = 10`$. If $`y`$ is inversely proportional to $`x`$ and $`y = 4`$ when $`x = 6`$, find $`y`$ when $`x = 8`$.

15. A pipeline processes $`12{,}000`$ images in $`8`$ minutes. Find its throughput in images per second, and the time needed for $`45{,}000`$ images.

16. Use dimensional analysis to find the memory in GB of a model with $`13 \times 10^9`$ parameters at $`2`$ bytes per parameter, and the cost of $`350{,}000`$ tokens at $`\$2`$ per million tokens.

17. A learning rate of $`0.1`$ is used with batch size $`256`$. Find the learning rate suggested for batch size $`1024`$ by the linear scaling rule and by the square-root rule.

18. A dataset has $`700`$, $`200`$, and $`100`$ samples in three classes. Compute the class weights $`w_c = \frac{N}{K\, n_c}`$ and verify that each class has the same total weight.

19. Split $`2000`$ samples with class ratio $`4:1`$ into training and validation sets in the ratio $`75:25`$, keeping the class ratio in both. Give the class counts in each set.

20. Divide the vector $`(5, 10, 20)`$ by $`5`$, and also apply min–max scaling to it. Which operation preserves the ratios between the entries?

21. In a loan audit, $`120`$ of $`200`$ applicants in group A and $`45`$ of $`100`$ applicants in group B are approved. Find both selection rates, the disparate impact ratio (B over A), the difference in percentage points, and say whether the four-fifths rule is violated.

22. A $`28`$ GB model is quantized to $`7`$ GB and then to $`3.5`$ GB. Give the compression ratios and the percent reduction in each case.

23. What power ratios correspond to $`20`$ dB, $`30`$ dB, and $`13`$ dB? Which dB value corresponds to a power ratio of $`2`$?

24. At $`20`$ tokens per parameter, how many training tokens would a model with $`3 \times 10^9`$ parameters use?

25. A training corpus of $`50`$ million documents is built from web pages, code, and books in the ratio $`6:3:1`$. How many documents come from each source?

26. Three models have ensemble weights in the ratio $`5:3:2`$ and predict probabilities $`0.9`$, $`0.5`$, and $`0.2`$. Compute the weights as decimals and the combined prediction.

27. A model gets $`90\%`$ accuracy trained on $`300`$ images. (a) Does it follow that it classifies $`540`$ of $`600`$ test images correctly? (b) Does it follow that training on $`600`$ images gives $`95\%`$ accuracy? Explain.

28. In an A/B test, $`30`$ of $`100`$ visitors convert with the new design and $`20`$ of $`100`$ with the old one. Compute the difference in rates, the relative risk, and the odds ratio.

29. Two test sets are in the ratio $`3:2`$. A model has accuracy $`90\%`$ on the first and $`70\%`$ on the second. What is its overall accuracy? What is the overall noise rate if two data sources in the ratio $`3:2`$ have noise rates $`20\%`$ and $`50\%`$?

30. A dataset has $`900`$ negative and $`100`$ positive training samples. Give the class counts after (a) undersampling the majority class to a $`1:1`$ ratio, (b) oversampling the minority class to a $`1:1`$ ratio, and (c) undersampling the majority class to a $`2:1`$ ratio. Which part of the data must *not* be resampled?

31. **Challenge.** Suppose $`\frac{a}{b} = \frac{c}{d} = k`$ with $`b, d, b + d > 0`$. Prove that $`\frac{a + c}{b + d} = k`$. What does this say about pooling the data of two groups with the same success rate?

### Answers to exercises

1.  $`18:24 = 3:4`$; $`45:60:75 = 3:4:5`$ (divide by $`15`$); $`0.6:1.5 = 6:15 = 2:5`$.

2.  $`\frac{2}{3} : \frac{5}{6} = \frac{4}{6} : \frac{5}{6} = 4:5`$.

3.  Positive to negative $`= 80:20 = 4:1`$; positive to total $`= 80:100 = 4:5`$ ($`80\%`$); imbalance ratio $`= 4`$ ($`4:1`$).

4.  Total $`1 + 3 = 4`$ parts: minority $`\frac{1}{4} = 25\%`$, majority $`\frac{3}{4} = 75\%`$.

5.  $`A:B = 8:12`$ and $`B:C = 12:15`$, so $`A:B:C = 8:12:15`$ and $`A:C = 8:15`$.

6.  $`5 \cdot 12 = 10x`$ gives $`x = 6`$. $`14 \cdot 9 = 21x`$ gives $`x = 6`$.

7.  $`6 \cdot 21 = 126 = 9 \cdot 14`$, so they are equivalent (both equal $`2:3`$).

8.  There are $`5`$ parts of $`240`$ each: $`720`$, $`240`$, $`240`$.

9.  There are $`9`$ parts of $`40`$ each: $`200`$, $`120`$, $`40`$.

10. $`1920 \times 1080`$ to width $`640`$ gives height $`640 \cdot \frac{9}{16} = 360`$, so $`640 \times 360`$. $`4000 \times 3000`$ to height $`600`$ gives width $`600 \cdot \frac{4}{3} = 800`$, so $`800 \times 600`$.

11. Resized to $`224 \times 126`$ ($`224 \cdot \frac{1080}{1920} = 126`$); padding $`224 - 126 = 98`$ rows, $`49`$ at the top and $`49`$ at the bottom.

12. $`p = 0.8`$: odds $`\frac{0.8}{0.2} = 4`$ ($`4:1`$), log-odds $`\ln 4 \approx 1.386`$. Odds $`3:2`$: $`p = \frac{3}{5} = 0.6`$. $`p = 0.2`$: odds $`\frac{0.2}{0.8} = 0.25`$ ($`1:4`$).

13. Prior odds $`\frac{0.05}{0.95} = 1:19`$. Posterior odds $`= 9 \times \frac{1}{19} = 9:19`$. Posterior probability $`\frac{9}{9 + 19} = \frac{9}{28} \approx 32.1\%`$.

14. Direct: $`k = \frac{12}{4} = 3`$, so $`y = 30`$. Inverse: $`k = 6 \cdot 4 = 24`$, so $`y = \frac{24}{8} = 3`$.

15. $`12{,}000`$ images in $`480`$ seconds gives $`25`$ images per second. For $`45{,}000`$ images: $`\frac{45{,}000}{25} = 1800`$ seconds, which is $`30`$ minutes.

16. $`13 \times 10^9 \times 2 \times 10^{-9} = 26`$ GB. Cost: $`350{,}000 \times \frac{2}{10^6} = \$0.70`$.

17. Linear rule: $`0.1 \times 4 = 0.4`$. Square-root rule: $`0.1 \times \sqrt{4} = 0.2`$.

18. $`N = 1000`$, $`K = 3`$: $`w_1 = \frac{1000}{3 \cdot 700} \approx 0.476`$, $`w_2 = \frac{1000}{3 \cdot 200} \approx 1.667`$, $`w_3 = \frac{1000}{3 \cdot 100} \approx 3.333`$. Each class has total weight $`\frac{N}{K} \approx 333.3`$ (for example $`700 \times 0.476 = 333.3`$).

19. Training: $`0.75 \cdot 2000 = 1500`$ samples, in the ratio $`4:1`$, so $`1200`$ and $`300`$. Validation: $`500`$ samples, so $`400`$ and $`100`$.

20. Dividing by $`5`$ gives $`(1, 2, 4)`$, which keeps the ratios $`1:2:4`$. Min–max scaling gives $`(0, \frac{1}{3}, 1)`$, where the ratios are lost (they are $`0:1:3`$). Division preserves ratios.

21. Rates: A $`= \frac{120}{200} = 60\%`$, B $`= \frac{45}{100} = 45\%`$. Disparate impact ratio $`= \frac{0.45}{0.60} = 0.75`$. Difference $`= 15`$ percentage points. Since $`0.75 < 0.8`$, the four-fifths rule flags possible adverse impact.

22. $`28:7 = 4:1`$, a $`75\%`$ reduction; $`28:3.5 = 8:1`$, an $`87.5\%`$ reduction.

23. $`20`$ dB $`\to 10^{2} = 100`$; $`30`$ dB $`\to 10^{3} = 1000`$; $`13`$ dB $`\to 10^{1.3} \approx 20`$. A ratio of $`2`$ is $`10 \log_{10} 2 \approx 3`$ dB.

24. $`3 \times 10^9 \times 20 = 6 \times 10^{10}`$, that is $`60`$ billion tokens.

25. There are $`10`$ parts of $`5`$ million each: $`30`$ million web, $`15`$ million code, $`5`$ million books.

26. Weights $`\frac{5}{10}, \frac{3}{10}, \frac{2}{10} = 0.5, 0.3, 0.2`$. Combined prediction $`= 0.5 \cdot 0.9 + 0.3 \cdot 0.5 + 0.2 \cdot 0.2 = 0.45 + 0.15 + 0.04 = 0.64`$.

27. \(a\) Only if the accuracy stays at $`90\%`$ on the new test set; then $`0.9 \times 600 = 540`$ is the *expected* number of correct predictions. Individual runs will vary. (b) No. Accuracy is a rate bounded by $`100\%`$ and does not scale in proportion to the training-set size; learning curves usually show diminishing returns, and the result depends on the model and the data.

28. Difference $`= 0.30 - 0.20 = 10`$ percentage points. Relative risk $`= \frac{0.30}{0.20} = 1.5`$. Odds ratio $`= \frac{30/70}{20/80} = \frac{0.4286}{0.25} \approx 1.71`$.

29. $`\frac{3 \cdot 0.9 + 2 \cdot 0.7}{5} = \frac{4.1}{5} = 82\%`$. Noise: $`\frac{3 \cdot 0.2 + 2 \cdot 0.5}{5} = \frac{1.6}{5} = 32\%`$.

30. \(a\) $`100:100`$ (total $`200`$). (b) $`900:900`$ (total $`1800`$; each positive sample repeated $`9`$ times). (c) $`200:100`$ (total $`300`$). The validation and test sets must keep the real class ratio and must not be resampled.

31. From $`a = kb`$ and $`c = kd`$ we get $`\frac{a + c}{b + d} = \frac{kb + kd}{b + d} = \frac{k(b + d)}{b + d} = k`$. If two groups have the same success rate $`k`$, the pooled success rate is also $`k`$. (Compare Exercise 28 of Chapter 3: when the rates differ, the pooled rate lies between them.)

## References

- Smith, R. T. (2017). *Mathematics: Its Power and Utility*. Cengage Learning.

- Larson, R., and Hostetler, R. P. (2013). *Precalculus with Limits*. Cengage Learning.

- Goodfellow, I., Bengio, Y., and Courville, A. (2016). *Deep Learning*. MIT Press.

- Goyal, P., et al. (2017). Accurate, large minibatch SGD: Training ImageNet in 1 hour. *arXiv:1706.02677*.

- Hoffmann, J., et al. (2022). Training compute-optimal large language models. *arXiv:2203.15556*.

- Siadati, S. (2021). *Mathematical and statistical foundations of AI*. https://doi.org/10.5281/zenodo.15713364

- He, H., and Garcia, E. A. (2009). Learning from imbalanced data. *IEEE Transactions on Knowledge and Data Engineering*, 21(9), 1263–1284.

- Chawla, N. V., Bowyer, K. W., Hall, L. O., and Kegelmeyer, W. P. (2002). SMOTE: Synthetic minority over-sampling technique. *Journal of Artificial Intelligence Research*, 16, 321–357.

- Barocas, S., Hardt, M., and Narayanan, A. (2023). *Fairness and Machine Learning: Limitations and Opportunities*. MIT Press.

# Basic Algebra and Equations

## Introduction

Algebra is arithmetic with a new kind of number: one we have not yet decided. A **variable** is a letter that stands for a quantity that is unknown, changing, or general. With variables we can state a rule once and apply it to every case: the area of a square of side $`s`$ is $`s^2`$ whatever $`s`$ is, and the prediction of a linear model is $`wx + b`$ whatever the input $`x`$ is. An **equation** says that two expressions have the same value, and **solving** it means finding the values of the variables for which this is true.

Everything in machine learning is written in this language. A model is an expression with unknown parameters, training is the search for the parameter values that make the model fit the data, and a loss function is an expression whose smallest value we want. Before calculus and linear algebra can be applied to these ideas, we need to be fluent in the basic grammar: how to read and rewrite expressions, how to solve linear equations and systems of equations, and how to handle quadratics, the simplest equations with a curved graph.

### Why start here?

Algebraic mistakes are the quietest bugs in AI code. A sign lost while distributing a minus, a wrong rearrangement of a formula, or a root computed carelessly produces output that looks plausible and is wrong. Why does the intersection of two lines solve a system of equations? Why does a quadratic loss have exactly one best parameter value? Why does the textbook formula for the roots of a quadratic give an inaccurate answer on a computer for some inputs? The answers are in this chapter.

### What you will learn

By the end of this chapter you should be able to:

- read, evaluate, expand, and simplify algebraic expressions, and see how an expression corresponds to a program;

- solve linear equations step by step, recognize equations with no solution or infinitely many solutions, and solve a formula for any variable;

- solve systems of two linear equations by substitution, elimination, and graphing, and use them to fit lines and curves through points;

- solve quadratic equations by factoring and by the quadratic formula, interpret the discriminant, and find the vertex of a parabola;

- explain why a quadratic loss has a unique minimum and how gradient descent approaches it;

- implement these methods in Python, including exact arithmetic and numerically stable versions.

### How to read this chapter

The usual conventions apply: blue boxes for definitions, gray boxes for worked examples, green boxes for AI connections, and red boxes for pitfalls. This chapter contains its own **code lab** (Section 5.7), whose complete scripts and notebook are in the companion repository, and ends with exercises with answers.

## Variables and Expressions

An **algebraic expression** is built from numbers, variables, and the operations of Chapter 2. In the expression $`4x + 7`$ the variable is $`x`$, the number $`4`$ multiplying it is its **coefficient**, and $`7`$ is a **constant**. The parts separated by plus or minus signs are the **terms**: $`4x`$ and $`7`$. A term with a variable raised to a power, such as $`2a^2`$ or $`-5a`$, belongs to a **polynomial**, an expression that is a sum of terms of the form (number)$`\times`$(variable)$`^{n}`$.

### Evaluating expressions

To **evaluate** an expression we substitute a value for each variable and follow the order of operations. If $`x = 3`$ then $`4x + 7 = 4 \cdot 3 + 7 = 19`$. For $`2a^2 - 5a + 6`$ with $`a = 2`$,
``` math
2 \cdot 2^2 - 5 \cdot 2 + 6 = 8 - 10 + 6 = 4.
```
Be careful with negative values: for $`x = -2`$ the expression $`3x^2 - 2x + 5`$ equals $`3 \cdot 4 + 4 + 5 = 21`$, because $`(-2)^2 = 4`$ and $`-2 \cdot (-2) = 4`$. Parentheses around the substituted number prevent sign errors.

An expression is exactly a recipe for a computation, and the same idea appears in programs: the code `4 * x + 7` is the expression $`4x + 7`$. Deep learning frameworks make the correspondence explicit by storing each expression as a **computational graph**, a tree whose leaves are numbers and variables and whose inner nodes are operations (Figure <a href="#fig:exprtree" data-reference-type="ref" data-reference="fig:exprtree">5.1</a>). The tree shows the order of operations directly: the multiplication sits below the addition, so it is performed first.

<figure id="fig:exprtree" data-latex-placement="H">
<p>*[Figure omitted in the Markdown version; see the PDF.]*</p>
<figcaption>The expression <span class="math inline">3<em>x</em> + 2</span> as a tree. Evaluation proceeds from the leaves up to the root.</figcaption>
</figure>

### Like terms and the distributive law

Terms that have the same variable part are called **like terms**, and they can be combined by adding their coefficients: $`5x + 3x = 8x`$ and $`2a^2 - 7a^2 = -5a^2`$. Terms with different variable parts, such as $`3x`$ and $`3x^2`$, cannot be combined. The tool that lets us remove parentheses is the distributive law of Chapter 2, $`a(b + c) = ab + ac`$, which holds for expressions as well as for numbers.

> **Example: Simplifying an expression**
>
> Simplify $`3(2x - 4) + 5x - 7`$. Distribute: $`6x - 12 + 5x - 7`$. Combine like terms: $`(6x + 5x) + (-12 - 7) = 11x - 19`$.

> **Example: Expanding products**
>
> \(a\) $`x(x + 2) = x^2 + 2x`$.\
> (b) $`(x + 3)(x - 5) = x \cdot x + x \cdot (-5) + 3 \cdot x + 3 \cdot (-5) = x^2 - 5x + 3x - 15 = x^2 - 2x - 15`$.\
> (c) $`(2x - 1)^2 = (2x - 1)(2x - 1) = 4x^2 - 2x - 2x + 1 = 4x^2 - 4x + 1`$.

> **Common Pitfall: Squaring a sum**
>
> $`(a + b)^2`$ is *not* $`a^2 + b^2`$. Writing out the product shows that $`(a + b)^2 = a^2 + 2ab + b^2`$; the middle term $`2ab`$ is easy to forget. Likewise $`-(x - 3) = -x + 3`$: the minus sign changes *every* term inside the parentheses.

### Factoring

**Factoring** is expanding in reverse: writing an expression as a product. The simplest case is a common factor, $`6x + 9 = 3(2x + 3)`$. Another is a quadratic of the form $`x^2 + px + q`$, which factors as $`(x + r)(x + s)`$ whenever two numbers $`r`$ and $`s`$ have sum $`p`$ and product $`q`$. For $`x^2 - 5x + 6`$ we need two numbers with sum $`-5`$ and product $`6`$, namely $`-2`$ and $`-3`$, so $`x^2 - 5x + 6 = (x - 2)(x - 3)`$. Factoring is the key to solving quadratic equations, as we will see in Section 5.5.

> **AI Connection: Polynomial features**
>
> A linear model can only draw straight lines. A simple way to let it fit curves is to feed it **polynomial features**: instead of the single input $`x`$ we give the model the vector $`(1, x, x^2, \dots, x^d)`$. The model $`w_0 + w_1 x + w_2 x^2`$ is a quadratic expression in $`x`$, but it is still *linear* in the unknown weights $`w_0, w_1, w_2`$, so the methods for linear equations in this chapter apply to finding them. Choosing the degree $`d`$ is a trade-off: a larger $`d`$ can fit more complicated patterns, but also fits the noise.

## Solving Linear Equations

A **linear equation** in one variable has the form $`ax + b = 0`$ with $`a \neq 0`$. To **solve** it means to find the value of $`x`$ that makes the statement true. The method rests on one principle.

> **Definition: The balance principle**
>
> An equation stays true if we do the *same* operation to both sides: add or subtract the same number, multiply or divide by the same *nonzero* number.

The goal is to **isolate** the variable by undoing the operations applied to it, in reverse order. Solving $`3x - 6 = 0`$: add $`6`$ to both sides to get $`3x = 6`$, then divide by $`3`$ to get $`x = 2`$. Geometrically, the solution is the point where the line $`y = 3x - 6`$ crosses the $`x`$-axis. Figure <a href="#fig:root" data-reference-type="ref" data-reference="fig:root">5.2</a> shows this for $`y = 2x - 4`$, whose root is $`x = 2`$.

<figure id="fig:root" data-latex-placement="H">
<p>*[Figure omitted in the Markdown version; see the PDF.]*</p>
<figcaption>The solution of <span class="math inline">2<em>x</em> − 4 = 0</span> is the point where the line <span class="math inline"><em>y</em> = 2<em>x</em> − 4</span> crosses the <span class="math inline"><em>x</em></span>-axis.</figcaption>
</figure>

> **Example: Variables on both sides**
>
> Solve $`5x + 10 = 3x - 2`$. Subtract $`3x`$ from both sides: $`2x + 10 = -2`$. Subtract $`10`$: $`2x = -12`$. Divide by $`2`$: $`x = -6`$. *Check* by substituting into the original equation: the left side is $`5(-6) + 10 = -20`$ and the right side is $`3(-6) - 2 = -20`$.

> **Example: Parentheses and fractions**
>
> \(a\) $`2(x - 3) = x + 4`$. Distribute: $`2x - 6 = x + 4`$. Subtract $`x`$ and add $`6`$: $`x = 10`$.\
> (b) $`\frac{x}{3} + \frac{1}{2} = \frac{5}{6}`$. Multiply every term by the common denominator $`6`$: $`2x + 3 = 5`$, so $`2x = 2`$ and $`x = 1`$.

Always check the answer by substituting it back. The check catches arithmetic slips at almost no cost.

### No solution and infinitely many solutions

If all the $`x`$-terms cancel, either of two special cases remains.

- $`2x + 1 = 2x + 5`$ becomes $`1 = 5`$, which is false for every $`x`$: the equation has **no solution** (the lines $`y = 2x + 1`$ and $`y = 2x + 5`$ are parallel).

- $`2(x + 1) = 2x + 2`$ becomes $`2 = 2`$, which is true for every $`x`$: the equation is an **identity**, with **infinitely many solutions** (both sides describe the same line).

### Solving a formula for one variable

The same steps rearrange a **literal equation**, one with several letters. Solving $`y = mx + b`$ for $`x`$: subtract $`b`$ and divide by $`m`$ (assuming $`m \neq 0`$), so $`x = \frac{y - b}{m}`$. Solving the temperature formula $`F = \frac{9}{5}C + 32`$ for $`C`$ gives $`C = \frac{5}{9}(F - 32)`$; for $`F = 98.6`$ this is $`\frac{5}{9} \cdot 66.6 = 37`$.

> **AI Connection: Decision boundaries and inverse transformations**
>
> In logistic regression a score $`z = wx + b`$ is turned into a probability by the sigmoid function, and the probability equals $`0.5`$ exactly when $`z = 0`$. The **decision boundary** is therefore the solution of the linear equation $`wx + b = 0`$, namely $`x = -\frac{b}{w}`$. With $`w = 0.8`$ and $`b = -4`$, the boundary is $`x = 5`$. To find the $`x`$ at which the probability reaches $`0.9`$ we need $`z = \ln 9 \approx 2.197`$ (the log-odds of Chapter 4), so $`0.8x - 4 = 2.197`$ and $`x = \frac{2.197 + 4}{0.8} \approx 7.75`$.
>
> Rearranging is also how we undo a preprocessing step. If features were standardized by $`z = \frac{x - \mu}{\sigma}`$, then $`x = \sigma z + \mu`$. With $`\mu = 50`$ and $`\sigma = 10`$, a standardized prediction of $`z = 1.5`$ corresponds to $`x = 10 \cdot 1.5 + 50 = 65`$ in the original units.

## Systems of Linear Equations

A **system** of equations is a collection of equations in the same variables, and a **solution** must satisfy all of them at once. We study systems of two equations in two unknowns, such as
``` math
\begin{cases}
x + y = 5 \\
2x - y = 1
\end{cases}
```
Each equation describes a line in the plane, and a solution is a point lying on both lines.

### Elimination and substitution

In **elimination**, we add or subtract multiples of the equations so that one variable disappears. Adding the two equations above removes $`y`$: $`3x = 6`$, so $`x = 2`$. Substituting into $`x + y = 5`$ gives $`y = 3`$. Check: $`2 \cdot 2 - 3 = 1`$.

In **substitution**, we solve one equation for a variable and substitute into the other. For
``` math
\begin{cases}
3x + 4y = 10 \\
x - y = 1
\end{cases}
```
the second equation gives $`x = y + 1`$. Substituting into the first, $`3(y + 1) + 4y = 10`$, so $`7y = 7`$, $`y = 1`$, and $`x = 2`$.

> **Example: When the numbers are not nice**
>
> Solve $`3x + 4y = 12`$ and $`x - 2y = 1`$. Substituting $`x = 1 + 2y`$ into the first equation gives $`3 + 6y + 4y = 12`$, so $`10y = 9`$ and $`y = 0.9`$. Then $`x = 1 + 1.8 = 2.8`$. Check: $`3(2.8) + 4(0.9) = 8.4 + 3.6 = 12`$ and $`2.8 - 2(0.9) = 1`$.

### Graphical interpretation and special cases

Graphing the equations makes the three possible outcomes visible (Figure <a href="#fig:systems" data-reference-type="ref" data-reference="fig:systems">5.3</a>). Two lines in a plane either cross at exactly one point (one solution), are parallel (no solution), or coincide (infinitely many solutions). For example, $`y = 2x + 1`$ and $`y = -x + 4`$ meet where $`2x + 1 = -x + 4`$, that is $`x = 1`$, $`y = 3`$. The lines $`y = 2x + 1`$ and $`y = 2x - 2`$ have the same slope and different intercepts, so they never meet.

<figure id="fig:systems" data-latex-placement="H">
<p>*[Figure omitted in the Markdown version; see the PDF.]*</p>
<figcaption>Left: two lines meeting in one point. Right: parallel lines, which never meet.</figcaption>
</figure>

In algebra, the special cases show up in the same way as for a single equation. Adding $`x + 2y = 3`$ and $`-x - 2y = -3`$ gives $`0 = 0`$ (the equations describe the same line: infinitely many solutions), while adding $`x + 2y = 3`$ and $`-x - 2y = 7`$ gives $`0 = 10`$ (parallel lines: no solution).

### Matrix form and the determinant

A system can be written compactly as $`A\mathbf{v} = \mathbf{b}`$, where for our first example
``` math
A = \begin{pmatrix} 1 & 1 \\ 2 & -1 \end{pmatrix}, \qquad
\mathbf{v} = \begin{pmatrix} x \\ y \end{pmatrix}, \qquad
\mathbf{b} = \begin{pmatrix} 5 \\ 1 \end{pmatrix}.
```
For the system $`ax + by = e`$, $`cx + dy = f`$ the number $`\det A = ad - bc`$ is called the **determinant**. If $`\det A \neq 0`$ there is exactly one solution, given by **Cramer’s rule**,
``` math
x = \frac{ed - bf}{ad - bc}, \qquad y = \frac{af - ec}{ad - bc}.
```
For our example $`\det A = 1 \cdot (-1) - 1 \cdot 2 = -3 \neq 0`$, and indeed there is a unique solution. If $`\det A = 0`$ the two lines are parallel or identical, and there is either no solution or infinitely many. This is the 2-by-2 case of the linear algebra developed in Part IV of the larger series, where systems with thousands of unknowns are solved by the same ideas.

### Fitting lines, curves, and weights

Systems of equations are how parameters are found from data. A line $`y = mx + b`$ passing through the points $`(1, 3)`$ and $`(3, 7)`$ must satisfy $`m + b = 3`$ and $`3m + b = 7`$. Subtracting gives $`2m = 4`$, so $`m = 2`$ and $`b = 1`$: the line is $`y = 2x + 1`$. This is linear regression in its simplest form, with exactly as many data points as unknowns. With more data points than unknowns, no line passes through all of them and we look for the line that fits best, which leads to the method of least squares in a later chapter.

The same idea fits a parabola $`y = ax^2 + bx + c`$ through three points. For $`(0, 3)`$, $`(1, 2)`$, $`(2, 3)`$ the equations are $`c = 3`$, $`a + b + c = 2`$, and $`4a + 2b + c = 3`$. Substituting $`c = 3`$ gives $`a + b = -1`$ and $`4a + 2b = 0`$, so $`b = -2a`$ and $`a - 2a = -1`$, which gives $`a = 1`$, $`b = -2`$. The parabola is $`y = x^2 - 2x + 3`$.

> **AI Connection: Ensemble weights as a system**
>
> Suppose two models predict a probability of $`0.8`$ and $`0.6`$ for some case, and we want weights $`a`$ and $`b`$ with $`a + b = 1`$ whose weighted prediction is a target value $`t`$. Then $`0.8a + 0.6b = t`$. For $`t = 0.7`$ the system gives $`a = b = 0.5`$, and for $`t = 0.75`$ it gives $`a = 0.75`$ and $`b = 0.25`$. Calibration and blending problems frequently reduce to a small linear system like this one.

## Quadratic Equations

A **quadratic equation** has the form $`ax^2 + bx + c = 0`$ with $`a \neq 0`$, and its graph $`y = ax^2 + bx + c`$ is a curve called a **parabola**. The solutions, called **roots**, are the points where the parabola crosses the $`x`$-axis (Figure <a href="#fig:parabola" data-reference-type="ref" data-reference="fig:parabola">5.4</a>).

<figure id="fig:parabola" data-latex-placement="H">
<p>*[Figure omitted in the Markdown version; see the PDF.]*</p>
<figcaption>The parabola <span class="math inline"><em>y</em> = <em>x</em><sup>2</sup> − 5<em>x</em> + 6</span> crosses the <span class="math inline"><em>x</em></span>-axis at its roots <span class="math inline">2</span> and <span class="math inline">3</span>. Its lowest point, the vertex, is at <span class="math inline">(2.5, −0.25)</span>.</figcaption>
</figure>

### Factoring and the zero-product rule

If a quadratic factors, the roots can be read off using the **zero-product rule**: if $`uv = 0`$ then $`u = 0`$ or $`v = 0`$. Since $`x^2 - 5x + 6 = (x - 2)(x - 3)`$, the equation $`x^2 - 5x + 6 = 0`$ holds exactly when $`x - 2 = 0`$ or $`x - 3 = 0`$, so $`x = 2`$ or $`x = 3`$. The same works for $`x^2 - 4x + 3 = (x - 1)(x - 3) = 0`$, which gives $`x = 1`$ or $`x = 3`$.

### The quadratic formula and the discriminant

Not every quadratic factors nicely, but every quadratic can be solved by the **quadratic formula**
``` math
x = \frac{-b \pm \sqrt{b^2 - 4ac}}{2a}.
```
It comes from completing the square, and it is the product of two simple facts: any quadratic can be rewritten as $`a\bigl(x + \frac{b}{2a}\bigr)^2 - \frac{b^2 - 4ac}{4a}`$, and a square root undoes a square. The quantity under the root, $`\Delta = b^2 - 4ac`$, is the **discriminant**, and it tells us what kind of roots to expect:

<div id="tab:discriminant">

| **Discriminant** | **Roots** | **Graph** |
|:---|:---|:---|
| $`\Delta > 0`$ | two different real roots | crosses the $`x`$-axis twice |
| $`\Delta = 0`$ | one repeated real root $`-\frac{b}{2a}`$ | touches the $`x`$-axis once |
| $`\Delta < 0`$ | two complex roots (conjugates) | does not reach the $`x`$-axis |

What the discriminant tells us.

</div>

> **Example: Applying the formula**
>
> \(a\) $`x^2 - 5x + 6 = 0`$: $`\Delta = 25 - 24 = 1`$, so $`x = \frac{5 \pm 1}{2} = 3`$ or $`2`$.\
> (b) $`2x^2 + 4x - 6 = 0`$: $`\Delta = 16 + 48 = 64`$, so $`x = \frac{-4 \pm 8}{4} = 1`$ or $`-3`$.\
> (c) $`x^2 - 6x + 9 = 0`$: $`\Delta = 36 - 36 = 0`$, so $`x = 3`$ is a repeated root, and indeed $`x^2 - 6x + 9 = (x - 3)^2`$.\
> (d) $`x^2 + 2x + 5 = 0`$: $`\Delta = 4 - 20 = -16 < 0`$. Using $`\sqrt{-16} = 4i`$ from Chapter 1, $`x = \frac{-2 \pm 4i}{2} = -1 \pm 2i`$.

Complex roots are not an error: they describe a situation where the real graph never touches the axis. In applications they signal oscillation. For example, the behavior of many linear dynamical systems, including some recurrent network updates, is governed by the roots of a characteristic quadratic, and complex roots correspond to oscillating behavior.

For any quadratic, the sum and product of the roots are $`r_1 + r_2 = -\frac{b}{a}`$ and $`r_1 r_2 = \frac{c}{a}`$ (Vieta’s formulas; see Exercise 25). Both are quick checks of a computed answer: for $`x^2 - 5x + 6`$ the roots $`2`$ and $`3`$ have sum $`5`$ and product $`6`$.

### The vertex

A parabola with $`a > 0`$ opens upward and has a lowest point, and with $`a < 0`$ it opens downward and has a highest point. This point is the **vertex**, at
``` math
x_v = -\frac{b}{2a}, \qquad y_v = a x_v^2 + b x_v + c.
```
It lies exactly halfway between the roots, when they exist. For $`y = x^2 - 5x + 6`$ the vertex is at $`x_v = 2.5`$ with $`y_v = -0.25`$.

### Quadratics on a computer

The quadratic formula is exact on paper, but it can fail in floating-point arithmetic. When $`b^2`$ is much larger than $`4ac`$, then $`\sqrt{b^2 - 4ac}`$ is almost equal to $`|b|`$, and one of the two roots involves subtracting two nearly equal numbers, which destroys most of the significant digits (Chapter 1). For $`x^2 - 10^8 x + 1 = 0`$ the true roots are about $`10^8`$ and $`10^{-8}`$, but the naive formula returns $`7.45 \times 10^{-9}`$ for the small root, an error of about $`25\%`$. The cure is to compute the root of larger magnitude first, using the sign of $`b`$ to avoid cancellation, and then to get the other root from the product $`r_1 r_2 = \frac{c}{a}`$. In this way the small root comes out as $`10^{-8}`$, correct to full precision. This is why numerical libraries do not use the textbook formula blindly.

> **AI Connection: A quadratic loss and gradient descent**
>
> Many learning problems reduce, near their optimum, to a quadratic. The simplest loss is $`L(w) = 2w^2 - 8w + 9`$ of a single parameter $`w`$. Its vertex is at $`w = \frac{8}{4} = 2`$ with $`L(2) = 1`$, so $`w = 2`$ is the unique best parameter; and since $`\Delta = 64 - 72 = -8 < 0`$, the loss never reaches $`0`$. In practice the optimum is not found with a formula but by **gradient descent**: repeat $`w \leftarrow w - \eta\, L'(w)`$ with $`L'(w) = 4w - 8`$ (the slope, from calculus) and a small learning rate $`\eta`$. Starting at $`w = 0`$ with $`\eta = 0.1`$, the updates are
> ``` math
> w: 0 \to 0.8 \to 1.28 \to 1.568 \to 1.7408 \to 1.8445 \to \cdots \to 2.
> ```
> Each step reduces the distance to the minimum by the factor $`1 - 4\eta = 0.6`$, so the distances are $`2, 1.2, 0.72, 0.432, \dots`$ (Figure <a href="#fig:gd" data-reference-type="ref" data-reference="fig:gd">5.5</a>). If the learning rate is too large the factor $`1 - 4\eta`$ has absolute value above $`1`$ and the iterates jump back and forth with growing size: with $`\eta = 0.6`$ the factor is $`-1.4`$, and the sequence $`0, 4.8, -1.92, 7.49, \dots`$ diverges. This is the simplest picture of why the learning rate matters.

<figure id="fig:gd" data-latex-placement="H">
<p>*[Figure omitted in the Markdown version; see the PDF.]*</p>
<figcaption>Gradient descent on <span class="math inline"><em>L</em>(<em>w</em>) = 2<em>w</em><sup>2</sup> − 8<em>w</em> + 9</span> with learning rate <span class="math inline">0.1</span>. Each step moves toward the vertex.</figcaption>
</figure>

## Applications in AI

### Linear models

A linear regression model predicts $`\hat{y} = mx + b`$ from an input $`x`$. Training chooses $`m`$ and $`b`$ so that the predictions are close to the data. With two data points the parameters are the solution of a $`2 \times 2`$ system; with many, they minimize a quadratic loss, whose minimum is found as in the previous section. A model with several inputs, $`\hat{y} = w_1 x_1 + w_2 x_2 + \dots + w_n x_n + b`$, is written $`\hat{y} = \mathbf{w}^{\top}\mathbf{x} + b`$, a weighted sum of the kind we met in Chapter 2.

### Features as algebraic transformations

Feature engineering is applied algebra: standardization $`x' = \frac{x - \mu}{\sigma}`$, min–max scaling, polynomial features $`x, x^2`$, and interaction terms such as $`x_1 x_2`$ are all expressions in the original variables. Each transformation has an inverse found by solving for $`x`$, which is how predictions are converted back to the original units.

### Constrained optimization

Optimization problems with a linear objective and linear constraints are called **linear programs**. Suppose we want to maximize $`R = 3a + 2b`$ subject to $`a + b \le 5`$, $`a \ge 0`$, $`b \ge 0`$, as when splitting a fixed budget of $`5`$ units between two activities with payoffs $`3`$ and $`2`$ per unit. The feasible region is a triangle with vertices $`(0,0)`$, $`(5,0)`$, and $`(0,5)`$, and the maximum of a linear function over such a region always occurs at a vertex. The values are $`R = 0, 15, 10`$, so the best choice is $`(a, b) = (5, 0)`$ with $`R = 15`$. Note that the constraints $`a, b \ge 0`$ matter: without them we could take $`a = 100`$ and $`b = -95`$ and obtain $`R = 110`$, and the problem would have no maximum at all.

### Embeddings: algebra with vectors

Word embeddings represent words as vectors, so that algebraic operations act on meanings. The classic example is that the vector for “king” minus “man” plus “woman” lies close to the vector for “queen”. This is an *approximate* statement about nearest neighbors in the embedding space, not an exact equation, and it works well for some word relations and poorly for others. We study vectors properly in Part IV.

## Code Lab: Algebra in Python

This lab turns the chapter into running code. You need Python 3.10 or newer, NumPy, and SymPy. The complete scripts (`lab1_expressions.py` to `lab4_quadratics.py`) and a Jupyter notebook are in the companion repository, in the folder `ch05_basic_algebra/`. Predict each output before you run the code.

### Lab 1: Expressions

SymPy manipulates expressions symbolically, while ordinary Python only evaluates them for numbers.

    import sympy as sp

    x = sp.symbols("x")
    print(sp.expand((x + 3) * (x - 5)))        # x**2 - 2*x - 15
    print(sp.expand((2 * x - 1) ** 2))         # 4*x**2 - 4*x + 1
    print(sp.factor(x ** 2 - 5 * x + 6))       # (x - 3)*(x - 2)
    print(sp.simplify(3 * (2 * x - 4) + 5 * x - 7))     # 11*x - 19

    def horner(coeffs, x):                     # 3x^2 - 2x + 5 as ((3x - 2)x + 5)
        result = 0
        for c in coeffs:
            result = result * x + c
        return result

    print(horner([3, -2, 5], -2))              # 21

A cheap way to catch an algebra mistake is to test the identity numerically. If two expressions are really equal, they agree at every point; if they disagree at even one point, the claimed identity is false.

    lhs   = lambda t: (t + 3) * (t - 5)
    right = lambda t: t ** 2 - 2 * t - 15       # the correct expansion
    wrong = lambda t: t ** 2 - 15               # a common mistake
    print(lhs(1), right(1), wrong(1))           # -16 -16 -14

At $`t = 1`$ the correct expansion agrees with the original, and the mistaken one exposes itself. Agreement at a single point is not a proof, so the repository script checks several random points, but a disagreement is a proof that the expansion is wrong.

### Lab 2: Linear equations

An exact solver for $`a_1 x + b_1 = a_2 x + b_2`$ that also detects the special cases:

    from fractions import Fraction

    def solve_linear(a1, b1, a2, b2):
        a, b = Fraction(a1) - Fraction(a2), Fraction(b2) - Fraction(b1)   # a x = b
        if a != 0:
            return b / a
        return "all real numbers" if b == 0 else "no solution"

    print(solve_linear(3, -6, 0, 0))     # 2
    print(solve_linear(5, 10, 3, -2))    # -6
    print(solve_linear(2, 1, 2, 5))      # no solution
    print(solve_linear(2, 2, 2, 2))      # all real numbers
    print(solve_linear(Fraction(1, 3), Fraction(1, 2), 0, Fraction(5, 6)))   # 1

Using `Fraction` keeps the arithmetic exact, so there is no rounding error even with fractional coefficients. Two AI applications from the chapter:

    import math
    w, b = 0.8, -4.0
    print(-b / w)                            # 5.0   decision boundary, p = 0.5
    z = math.log(0.9 / 0.1)
    print(round((z - b) / w, 4))             # 7.7465  where p = 0.9

    mu, sigma = 50, 10
    print(sigma * 1.5 + mu, (42 - mu) / sigma)    # 65.0 -0.8

### Lab 3: Systems of equations

A $`2 \times 2`$ solver based on the determinant, which also classifies degenerate systems:

    def solve_2x2(a, b, e, c, d, f):
        a, b, e, c, d, f = (Fraction(v) for v in (a, b, e, c, d, f))
        det = a * d - b * c
        if det != 0:
            return "unique", ((e * d - b * f) / det, (a * f - e * c) / det)
        if a == b == c == d == 0:
            return ("infinite", None) if e == f == 0 else ("none", None)
        consistent = (a * f - c * e == 0) and (b * f - d * e == 0)
        return ("infinite", None) if consistent else ("none", None)

    print(solve_2x2(1, 1, 5, 2, -1, 1))     # ('unique', (2, 3))
    print(solve_2x2(3, 4, 12, 1, -2, 1))    # ('unique', (14/5, 9/10))
    print(solve_2x2(1, 2, 3, 2, 4, 7))      # ('none', None)       parallel
    print(solve_2x2(1, 2, 3, 2, 4, 6))      # ('infinite', None)   same line

The same problems in matrix form with NumPy, plus a singular matrix:

    import numpy as np

    A = np.array([[1, 1], [2, -1]], dtype=float)
    print(np.linalg.solve(A, [5, 1]), np.linalg.det(A))     # [2. 3.] -3.0
    S = np.array([[1, 2], [2, 4]], dtype=float)
    print(np.linalg.det(S))                                 # 0.0
    # np.linalg.solve(S, [3, 7]) raises LinAlgError: Singular matrix

Fitting a line through two points and a parabola through three, by solving the equations for the unknown coefficients:

    V = np.vander([0, 1, 2], 3)                  # rows [x^2, x, 1]
    print(np.linalg.solve(V, [3, 2, 3]))         # [ 1. -2.  3.]   y = x^2 - 2x + 3
    print(np.linalg.solve(V, [1, 2, 5]))         # [1. 0. 1.]      y = x^2 + 1

    for target in (0.7, 0.75):                   # ensemble weights a + b = 1
        print(np.linalg.solve([[1, 1], [0.8, 0.6]], [1, target]))
    # [0.5 0.5]  and  [0.75 0.25]

### Lab 4: Quadratics and optimization

The textbook formula and a stable version that uses the product of the roots:

    import cmath, math

    def sqrt_disc(a, b, c):
        d = b * b - 4 * a * c
        return math.sqrt(d) if d >= 0 else cmath.sqrt(d)    # real when possible

    def roots_naive(a, b, c):
        s = sqrt_disc(a, b, c)
        return (-b + s) / (2 * a), (-b - s) / (2 * a)

    def roots_stable(a, b, c):
        s = sqrt_disc(a, b, c)
        q = -(b + (s if b >= 0 else -s)) / 2     # no cancellation in b +- s
        return q / a, c / q                      # the product of the roots is c/a

    print(roots_stable(1, -5, 6))                # (2.0, 3.0) up to order
    print(roots_stable(1, 2, 5))                 # ((-1-2j), (-1+2j)) up to order
    print(roots_naive(1, -1e8, 1)[1])            # 7.450580596923828e-09   wrong
    print(roots_stable(1, -1e8, 1)[1])           # 1e-08                   correct

Finally, gradient descent on the quadratic loss of the chapter, and the linear program:

    def gradient_descent(a, b, c, w0, lr, steps):
        ws = [w0]
        for _ in range(steps):
            ws.append(ws[-1] - lr * (2 * a * ws[-1] + b))     # f'(w) = 2aw + b
        return ws

    ws = gradient_descent(2, -8, 9, 0.0, 0.1, 5)
    print([round(w, 4) for w in ws])      # [0.0, 0.8, 1.28, 1.568, 1.7408, 1.8445]
    print([round(2 - w, 4) for w in ws])  # [2.0, 1.2, 0.72, 0.432, 0.2592, 0.1555]
    print([round(w, 2) for w in gradient_descent(2, -8, 9, 0.0, 0.6, 4)])
    # [0.0, 4.8, -1.92, 7.49, -5.68]   learning rate too large: it diverges

    print([3 * a + 2 * b for a, b in [(0, 0), (5, 0), (0, 5)]])    # [0, 15, 10]

> **AI Connection: What the lab shows**
>
> Exact arithmetic (`Fraction`) and symbolic algebra (SymPy) protect against rounding and algebra slips, a numerical identity check is a cheap test of a derivation, and a formula that is exact on paper, such as the quadratic formula, can lose most of its accuracy on a computer. The gradient-descent run shows the central trade-off of the learning rate: too small is slow, and too large diverges.

### Lab exercises

1.  **(Basic)** Write `horner(coeffs, x)` and check it against the direct formula $`\sum_i c_i x^{n-i}`$ for random polynomials. How many multiplications does each use for a polynomial of degree $`n`$?

2.  **(Applied)** Write `solve_linear(a1, b1, a2, b2)` using `Fraction` and return `"no solution"` or `"all real numbers"` in the special cases. Compare it with SymPy for $`20`$ random equations.

3.  **(Applied)** Write `solve_2x2` so that it correctly handles a row of zeros, such as $`0x + 0y = 5`$. Compare it with `np.linalg.solve` on random systems with integer coefficients.

4.  **(Applied)** Write `fit_line(p1, p2)` returning exact slope and intercept, and raising an error for a vertical line. Why can a vertical line not be written as $`y = mx + b`$?

5.  **(Coding)** Write `quadratic_roots(a, b, c)` that is numerically stable. Show that it solves $`x^2 - 10^8 x + 1 = 0`$ accurately, and that your two roots satisfy $`r_1 + r_2 = -b/a`$ and $`r_1 r_2 = c/a`$.

6.  **(Challenge)** Run gradient descent on $`f(w) = a w^2 + bw + c`$ and show experimentally that the error shrinks by the factor $`1 - 2a\eta`$ per step. For which learning rates does the method converge? Verify with $`a = 2`$ and learning rates $`0.1`$, $`0.25`$, $`0.5`$, $`0.6`$.

## Common Mistakes to Avoid

1.  **Changing only one side of an equation.** Whatever you do to one side, do to the other.

2.  **Dividing by an expression that may be zero.** Dividing both sides by $`x`$ can lose the solution $`x = 0`$.

3.  **Losing signs when distributing.** $`-(x - 3) = -x + 3`$, and $`-3(x - 2) = -3x + 6`$.

4.  **Squaring a sum term by term.** $`(a + b)^2 = a^2 + 2ab + b^2`$, not $`a^2 + b^2`$.

5.  **Forgetting to check the answer.** Substitute back into the original equation.

6.  **Ignoring special cases.** If the variable cancels, the equation has either no solution or infinitely many.

7.  **Mixing up the quadratic formula.** The denominator is $`2a`$ for the whole numerator, and the term under the root is $`b^2 - 4ac`$, not $`b^2 - 4a c^2`$.

8.  **Forgetting the second root** (the $`\pm`$) or dropping complex roots without noticing the discriminant is negative.

9.  **Using the textbook quadratic formula on a computer without a stability check** when $`b^2 \gg 4ac`$.

10. **Optimizing without constraints.** A linear objective with missing constraints can have no maximum.

## Summary

Algebra extends arithmetic with variables. Expressions can be evaluated, expanded, simplified, and factored, and each expression corresponds to a computation, which frameworks store as a graph. Linear equations are solved by applying the same operation to both sides until the variable is isolated, with the special cases of no solution and infinitely many solutions, and the same rearranging gives decision boundaries and inverse transformations in AI. Systems of two linear equations are solved by elimination, substitution, or graphing; they have one solution, none, or infinitely many, according to whether the determinant $`ad - bc`$ is nonzero or zero, and they are the tool for finding parameters from data. Quadratic equations are solved by factoring or by the quadratic formula, with the discriminant deciding between two real, one repeated, and two complex roots, and the vertex giving the extreme value. A quadratic loss has a unique minimum, which gradient descent approaches at a rate set by the learning rate, and the quadratic formula needs a stable form on a computer.

The next chapter turns these expressions into functions and their graphs.

### Key terms

variable, constant, coefficient, term, expression, polynomial; substitution, like terms, distributive law, expansion, factoring; equation, solution, balance principle, identity, literal equation; system of equations, substitution, elimination, determinant, Cramer’s rule, matrix form; quadratic equation, parabola, root, zero-product rule, quadratic formula, discriminant, vertex, Vieta’s formulas; polynomial features, decision boundary, linear program; gradient descent, learning rate, numerical stability.

## Exercises

1.  Evaluate $`3x^2 - 2x + 5`$ at $`x = -2`$.

2.  Simplify $`3(2x - 4) + 5x - 7`$.

3.  Expand $`(x + 3)(x - 5)`$ and $`(2x - 1)^2`$.

4.  Solve $`5x - 3 = 2x + 9`$.

5.  Solve $`2(x - 3) = x + 4`$.

6.  Solve $`\frac{x}{3} + \frac{1}{2} = \frac{5}{6}`$.

7.  Decide whether each equation has one solution, none, or infinitely many: $`2x + 1 = 2x + 5`$; $`2(x + 1) = 2x + 2`$; $`3x = 9`$.

8.  Solve $`y = mx + b`$ for $`x`$. Convert $`98.6\,^{\circ}`$F to Celsius using $`F = \frac{9}{5}C + 32`$.

9.  A logistic model has score $`z = 0.8x - 4`$. At which $`x`$ is the probability $`0.5`$? At which $`x`$ is it $`0.9`$?

10. Features were standardized with $`\mu = 50`$ and $`\sigma = 10`$. Which original value $`x`$ corresponds to $`z = 1.5`$, and which $`z`$ to $`x = 42`$?

11. Solve the system $`x + y = 5`$, $`2x - y = 1`$.

12. Solve the system $`3x + 4y = 12`$, $`x - 2y = 1`$.

13. Solve by elimination: $`2x + 3y = 7`$, $`4x - 3y = 5`$.

14. How many solutions does each system have? (a) $`x + 2y = 3`$, $`2x + 4y = 6`$; (b) $`x + 2y = 3`$, $`2x + 4y = 7`$; (c) $`x + 2y = 3`$, $`2x - y = 1`$. Use the determinant.

15. Find the line through $`(1, 3)`$ and $`(3, 7)`$, and the line through $`(2, 5)`$ and $`(4, 1)`$.

16. Two models predict $`0.8`$ and $`0.6`$. Find weights $`a, b`$ with $`a + b = 1`$ giving a combined prediction of $`0.7`$, and of $`0.75`$.

17. Find the parabola $`y = ax^2 + bx + c`$ through $`(0, 3)`$, $`(1, 2)`$, $`(2, 3)`$.

18. Solve $`x^2 - 4x + 3 = 0`$ by factoring and by the quadratic formula.

19. Solve $`2x^2 + 4x - 6 = 0`$.

20. Compute the discriminant and describe the roots of $`x^2 - 6x + 9`$, $`x^2 + x + 1`$, and $`3x^2 - 2x - 1`$. Find the roots.

21. For $`f(w) = 2w^2 - 8w + 9`$ find the vertex and decide whether $`f`$ has real roots.

22. For $`f(w) = (w - 3)^2`$ with $`f'(w) = 2(w - 3)`$, start at $`w_0 = 0`$ with learning rate $`\eta = 0.25`$ and compute $`w_1, w_2, w_3`$. What happens with $`\eta = 1`$?

23. Maximize $`R = 3a + 2b`$ subject to $`a + b \le 5`$ and $`a, b \ge 0`$. Show that without $`a, b \ge 0`$ the problem has no maximum.

24. Explain why the naive quadratic formula loses accuracy for $`x^2 - 10^8 x + 1 = 0`$, and compute the small root accurately from the large root.

25. **Challenge.** Let $`r_1, r_2`$ be the roots of $`ax^2 + bx + c`$. By comparing $`a(x - r_1)(x - r_2)`$ with $`ax^2 + bx + c`$, prove that $`r_1 + r_2 = -\frac{b}{a}`$ and $`r_1 r_2 = \frac{c}{a}`$. Use this to explain the stable method.

### Answers to exercises

1.  $`3 \cdot 4 - 2(-2) + 5 = 12 + 4 + 5 = 21`$.

2.  $`6x - 12 + 5x - 7 = 11x - 19`$.

3.  $`(x + 3)(x - 5) = x^2 - 2x - 15`$; $`(2x - 1)^2 = 4x^2 - 4x + 1`$.

4.  $`3x = 12`$, so $`x = 4`$.

5.  $`2x - 6 = x + 4`$, so $`x = 10`$.

6.  Multiply by $`6`$: $`2x + 3 = 5`$, so $`x = 1`$.

7.  $`2x + 1 = 2x + 5`$: none ($`1 = 5`$). $`2(x + 1) = 2x + 2`$: infinitely many ($`2 = 2`$). $`3x = 9`$: one solution, $`x = 3`$.

8.  $`x = \frac{y - b}{m}`$ (for $`m \neq 0`$). $`C = \frac{5}{9}(98.6 - 32) = 37`$.

9.  $`p = 0.5`$ at $`z = 0`$: $`x = 5`$. $`p = 0.9`$ at $`z = \ln 9 \approx 2.197`$: $`x = \frac{2.197 + 4}{0.8} \approx 7.75`$.

10. $`x = 10 \cdot 1.5 + 50 = 65`$; $`z = \frac{42 - 50}{10} = -0.8`$.

11. Adding: $`3x = 6`$, so $`x = 2`$, $`y = 3`$.

12. $`x = 1 + 2y`$; $`3 + 6y + 4y = 12`$, so $`y = 0.9`$ and $`x = 2.8`$.

13. Adding: $`6x = 12`$, so $`x = 2`$; then $`3y = 3`$, so $`y = 1`$.

14. \(a\) $`\det = 1 \cdot 4 - 2 \cdot 2 = 0`$ and the equations are proportional: infinitely many. (b) $`\det = 0`$ but the right sides are not proportional ($`3`$ versus $`7`$): none. (c) $`\det = 1 \cdot (-1) - 2 \cdot 2 = -5 \neq 0`$: exactly one, namely $`(1, 1)`$.

15. Slope $`\frac{7 - 3}{3 - 1} = 2`$, intercept $`3 - 2 = 1`$: $`y = 2x + 1`$. Slope $`\frac{1 - 5}{4 - 2} = -2`$, so $`y - 5 = -2(x - 2)`$, that is $`y = -2x + 9`$.

16. $`a + b = 1`$ and $`0.8a + 0.6b = 0.7`$: $`0.8a + 0.6(1 - a) = 0.7`$ gives $`0.2a = 0.1`$, so $`a = b = 0.5`$. For $`0.75`$: $`0.2a = 0.15`$, so $`a = 0.75`$, $`b = 0.25`$.

17. $`c = 3`$; $`a + b = -1`$ and $`4a + 2b = 0`$ give $`b = -2a`$, $`a = 1`$, $`b = -2`$: $`y = x^2 - 2x + 3`$.

18. $`(x - 1)(x - 3) = 0`$ gives $`x = 1`$ or $`3`$. Formula: $`\Delta = 16 - 12 = 4`$, $`x = \frac{4 \pm 2}{2} = 3`$ or $`1`$.

19. $`\Delta = 64`$, $`x = \frac{-4 \pm 8}{4} = 1`$ or $`-3`$.

20. $`x^2 - 6x + 9`$: $`\Delta = 0`$, repeated root $`3`$. $`x^2 + x + 1`$: $`\Delta = -3`$, complex roots $`\frac{-1 \pm i\sqrt{3}}{2}`$. $`3x^2 - 2x - 1`$: $`\Delta = 4 + 12 = 16`$, roots $`\frac{2 \pm 4}{6} = 1`$ and $`-\frac{1}{3}`$.

21. Vertex at $`w = -\frac{-8}{4} = 2`$, $`f(2) = 8 - 16 + 9 = 1`$. $`\Delta = 64 - 72 = -8 < 0`$, so there are no real roots; the minimum value $`1`$ is positive.

22. $`w_1 = 0 - 0.25 \cdot 2(0 - 3) = 1.5`$; $`w_2 = 1.5 - 0.25 \cdot 2(-1.5) = 2.25`$; $`w_3 = 2.25 + 0.375 = 2.625`$ (the error halves each step). With $`\eta = 1`$: $`w_1 = 6`$, $`w_2 = 0`$, $`w_3 = 6, \dots`$ The iterates oscillate between $`0`$ and $`6`$ forever, because the factor is $`1 - 2\eta = -1`$.

23. Vertices $`(0,0), (5,0), (0,5)`$ give $`R = 0, 15, 10`$, so the maximum is $`15`$ at $`(5, 0)`$. Without $`a, b \ge 0`$, taking $`a = 100`$, $`b = -95`$ gives $`R = 300 - 190 = 110`$, and larger $`a`$ gives larger $`R`$, so there is no maximum.

24. $`\sqrt{b^2 - 4ac}`$ is nearly equal to $`|b| = 10^8`$, so $`-b - \sqrt{b^2 - 4ac}`$ subtracts two nearly equal numbers and loses most of its digits (the naive formula gives $`7.45 \times 10^{-9}`$). The large root is about $`10^8`$, and the product of the roots is $`\frac{c}{a} = 1`$, so the small root is $`\frac{1}{10^8} = 10^{-8}`$.

25. $`a(x - r_1)(x - r_2) = ax^2 - a(r_1 + r_2)x + a r_1 r_2`$. Equating coefficients with $`ax^2 + bx + c`$: $`-a(r_1 + r_2) = b`$ and $`a r_1 r_2 = c`$, so $`r_1 + r_2 = -\frac{b}{a}`$ and $`r_1 r_2 = \frac{c}{a}`$. The stable method computes the large-magnitude root without cancellation and gets the other from $`r_2 = \frac{c}{a r_1}`$, which involves only a division and so loses no accuracy.

## References

- Stewart, J. (2015). *Precalculus: Mathematics for Calculus*. Cengage Learning.

- Lay, D. C. (2012). *Linear Algebra and Its Applications*. Pearson.

- Anton, H., Bivens, I., and Davis, S. (2013). *Calculus: Early Transcendentals*. Wiley.

- Goldberg, D. (1991). What every computer scientist should know about floating-point arithmetic. *ACM Computing Surveys*, 23(1), 5–48.

- Goodfellow, I., Bengio, Y., and Courville, A. (2016). *Deep Learning*, Chapter 4: Numerical Computation. MIT Press.

- Meurer, A., et al. (2017). SymPy: symbolic computing in Python. *PeerJ Computer Science*, 3, e103.

- Siadati, S. (2010). *Fundamentals of Mathematics for Data Science*. <https://doi.org/10.13140/RG.2.2.31142.75841/3>

# Functions and Graphs

## Introduction

A **function** is a rule that turns an input into an output, with the guarantee that the same input always gives the same output. The area of a circle is a function of its radius, the temperature in Fahrenheit is a function of the temperature in Celsius, and the price predicted by a model is a function of the features of a house. If $`f(x) = 3x + 2`$ and $`x`$ is the size of a house in hundreds of square meters, then $`f(x)`$ could be a (very simple) predicted price in thousands of dollars. A **graph** is a picture of a function: it shows at a glance where the function grows, shrinks, levels off, or breaks.

In AI everything is a function. A trained model is a function from inputs to predictions; each layer of a neural network is a function; activation functions decide how a neuron responds; loss functions turn the model’s mistakes into a single number; and probability densities are functions that describe how likely each value is. Training means choosing the function, within a family, that fits the data best, and the family is described by the types of functions in this chapter.

### Why start here?

Misreading a function or a graph leads directly to modeling errors. Why does a network with ten linear layers behave exactly like one linear layer? Why does the sigmoid “stop learning” when its input is large? Why does the cross-entropy loss explode when a model is confidently wrong? Why can a probability *density* be larger than $`1`$? Why does a plot with a logarithmic axis tell a different story from a linear one? Each answer is a property of a function that you can see in its graph.

### What you will learn

By the end of this chapter you should be able to:

- define a function with its domain, codomain, and range, apply the vertical line test, find the domain of a formula, and work with piecewise functions;

- compose functions, find inverse functions, and use symmetry (even and odd functions);

- recognize and describe the main families: linear, quadratic, exponential, logarithmic, trigonometric, and rational functions;

- graph a function from a table of values and read intercepts, slope, vertex, asymptotes, and rates of change from a graph;

- transform a graph by shifting, scaling, and reflecting, and recognize these operations in AI formulas such as $`\sigma(kx)`$, standardization, and softmax temperature;

- explain the role of activation functions, loss functions, densities, and composition in AI, and plot and inspect them in Python.

### How to read this chapter

The conventions are as before: blue boxes for definitions, gray for examples, green for AI connections, and red for pitfalls. This chapter contains its own **code lab** (Section 6.7), with full scripts and a notebook in the companion repository, followed by exercises with answers.

## Definition of a Function

> **Definition: Function**
>
> A **function** $`f`$ from a set $`X`$ to a set $`Y`$ is a rule that assigns to each element $`x \in X`$ *exactly one* element $`y \in Y`$, written $`y = f(x)`$. The set $`X`$ is the **domain**, the set $`Y`$ is the **codomain**, and the set of outputs that actually occur, $`\{f(x) : x \in X\}`$, is the **range**.

This is the definition from Chapter 1, now applied to numbers. For $`f(x) = x^2`$ with domain $`\mathbb{R}`$ the codomain may be taken as $`\mathbb{R}`$ while the range is $`[0, \infty)`$, since a square is never negative. A function can be given in four equivalent ways: by a **formula** ($`f(x) = x^2`$), by a **table** of input–output pairs, by a **graph**, or by a **program**: `def f(x): return x**2`. A program is the most literal definition of a function, which is why the language of functions is so natural in AI.

### The vertical line test

A relation between $`x`$ and $`y`$ is a function only if no input has two different outputs. On a graph this means that no vertical line meets the curve more than once, the **vertical line test**. The equation $`y = x^2`$ passes: each $`x`$ gives one $`y`$. The equation $`x^2 + y^2 = 1`$, a circle, fails: at $`x = 0`$ there are two points, $`y = 1`$ and $`y = -1`$ (Figure <a href="#fig:vlt" data-reference-type="ref" data-reference="fig:vlt">6.1</a>). The circle is a perfectly good *relation*, but it is not a function $`y = f(x)`$. A model that gave two different predictions for the same input would be useless, which is why prediction models are functions.

<figure id="fig:vlt" data-latex-placement="H">
<p>*[Figure omitted in the Markdown version; see the PDF.]*</p>
<figcaption>The vertical line test. Left: the circle <span class="math inline"><em>x</em><sup>2</sup> + <em>y</em><sup>2</sup> = 1</span> is not a function. Right: the parabola <span class="math inline"><em>y</em> = <em>x</em><sup>2</sup></span> is.</figcaption>
</figure>

### Domains

Unless told otherwise, the **domain** of a formula is the set of all inputs for which it makes sense. Three restrictions cover almost every case:

- **No division by zero.** The domain of $`\frac{1}{x - 3}`$ is all $`x \neq 3`$.

- **No even roots of negative numbers** (in the real numbers). The domain of $`\sqrt{x - 2}`$ is $`x \ge 2`$, and the domain of $`\sqrt{4 - x^2}`$ is $`-2 \le x \le 2`$.

- **Logarithms need positive inputs.** The domain of $`\ln(x + 1)`$ is $`x > -1`$.

Programs enforce the domain by raising errors: `math.log(0)` and `math.sqrt(-1)` both raise a `ValueError`, and a division by zero stops the computation. In array code the failures are quieter: NumPy returns `nan` or `inf` and continues, and these values can silently spread through a computation (Chapter 2).

### Piecewise functions

A **piecewise function** uses different formulas on different parts of its domain. The absolute value is the simplest,
``` math
|x| = \begin{cases} x & \text{if } x \ge 0, \\ -x & \text{if } x < 0, \end{cases}
```
and so is the **step function** used by the neuron of Chapter 1. Two piecewise functions dominate neural networks: the ReLU, $`\max(0, x)`$, equal to $`0`$ for negative $`x`$ and to $`x`$ otherwise, and the **leaky ReLU**, which uses $`x`$ for $`x > 0`$ and $`\alpha x`$ with a small constant such as $`\alpha = 0.01`$ for $`x \le 0`$.

### Composition

Applying one function after another is **composition**: $`(f \circ g)(x) = f(g(x))`$. The rightmost function acts first (Figure <a href="#fig:compose" data-reference-type="ref" data-reference="fig:compose">6.2</a>). The order matters. With $`f(x) = 2x + 1`$ and $`g(x) = x^2`$,
``` math
f(g(2)) = f(4) = 9, \qquad g(f(2)) = g(5) = 25.
```
In general $`f(g(x)) = 2x^2 + 1`$ while $`g(f(x)) = (2x + 1)^2 = 4x^2 + 4x + 1`$.

<figure id="fig:compose" data-latex-placement="H">
<p>*[Figure omitted in the Markdown version; see the PDF.]*</p>
<figcaption>Composition: the output of <span class="math inline"><em>g</em></span> becomes the input of <span class="math inline"><em>f</em></span>.</figcaption>
</figure>

> **AI Connection: A network is a composition, and depth needs nonlinearity**
>
> A neural network is a composition of layers, $`\text{output} = f_L(\cdots f_2(f_1(x)))`$. Composition has a crucial consequence for linear layers. If $`f(x) = 2x + 1`$ and $`g(x) = 3x - 2`$, then
> ``` math
> g(f(x)) = 3(2x + 1) - 2 = 6x + 1,
> ```
> which is again a linear function. In general a composition of linear functions is linear, so a network built only from linear layers, however deep, can represent only what a single linear layer can. A nonlinear **activation function** between the layers is what makes depth useful. This is the algebraic reason behind the XOR problem of Chapter 1: no single linear threshold unit computes XOR, but two layers with a nonlinear activation do (Section 6.6).

### Inverse functions

An **inverse** function undoes a function. If $`f`$ turns $`x`$ into $`y`$, then $`f^{-1}`$ turns $`y`$ back into $`x`$:
``` math
f^{-1}(f(x)) = x \quad\text{and}\quad f\bigl(f^{-1}(y)\bigr) = y.
```
To find the inverse of a formula, write $`y = f(x)`$, solve for $`x`$ using the methods of Chapter 5, and swap the letters. For $`f(x) = 2x + 3`$ we get $`x = \frac{y - 3}{2}`$, so $`f^{-1}(x) = \frac{x - 3}{2}`$. A function has an inverse only if it is **one-to-one**: different inputs give different outputs, which on a graph means that every horizontal line meets the curve at most once (the **horizontal line test**). The function $`x^2`$ fails it, since $`(-2)^2 = 2^2`$, but restricted to $`x \ge 0`$ it has the inverse $`\sqrt{x}`$.

The graphs of $`f`$ and $`f^{-1}`$ are mirror images in the line $`y = x`$, because swapping $`x`$ and $`y`$ reflects the plane in that line. Figure <a href="#fig:invpair" data-reference-type="ref" data-reference="fig:invpair">6.3</a> shows the most important pair, $`2^x`$ and $`\log_2 x`$.

<figure id="fig:invpair" data-latex-placement="H">
<p>*[Figure omitted in the Markdown version; see the PDF.]*</p>
<figcaption>An inverse pair. The point <span class="math inline">(3, 8)</span> on <span class="math inline">2<sup><em>x</em></sup></span> corresponds to <span class="math inline">(8, 3)</span> on <span class="math inline">log<sub>2</sub><em>x</em></span>.</figcaption>
</figure>

> **AI Connection: Sigmoid and logit are inverses**
>
> The sigmoid $`\sigma(x) = \frac{1}{1 + e^{-x}}`$ maps any real number to $`(0, 1)`$, and its inverse is the log-odds function $`\text{logit}(p) = \ln\frac{p}{1 - p}`$ of Chapter 4, which maps $`(0, 1)`$ back to all real numbers. This pair is why a classifier can work with unbounded scores internally and still output probabilities, and why $`e^{x}`$ and $`\ln x`$ appear in almost every loss function.

### Symmetry: even and odd functions

A function is **even** if $`f(-x) = f(x)`$ and **odd** if $`f(-x) = -f(x)`$. Even functions, such as $`x^2`$ and $`\cos x`$, have graphs symmetric about the $`y`$-axis; odd functions, such as $`x^3`$, $`\sin x`$, and $`\tanh x`$, are symmetric about the origin. The sigmoid is neither, but it has a related symmetry: $`\sigma(-x) = 1 - \sigma(x)`$, so the probability assigned to one class is the complement of the other.

## Types of Functions

Functions come in families that share a shape and a behavior. Learning to recognize the family from a formula or a graph is the first step in choosing a model. Figure <a href="#fig:gallery" data-reference-type="ref" data-reference="fig:gallery">6.4</a> shows six of them, and Table <a href="#tab:families" data-reference-type="ref" data-reference="tab:families">6.1</a> summarizes them.

<figure id="fig:gallery" data-latex-placement="H">
<p>*[Figure omitted in the Markdown version; see the PDF.]*</p>
<figcaption>Six families of functions: linear, quadratic, exponential, logarithmic, sine, and reciprocal.</figcaption>
</figure>

### Linear functions

A **linear function** $`f(x) = mx + b`$ has a graph that is a straight line. The number $`m`$ is the **slope**: the change in output per unit change in input (“rise over run”). The number $`b`$ is the **intercept**, the value at $`x = 0`$. A constant rate of change is the signature of a linear function. If a factory’s cost is $`\$500`$ plus $`\$12`$ per unit, then $`C(n) = 12n + 500`$, and every additional unit costs exactly $`\$12`$. Linear models are the simplest in machine learning, and, as Chapter 5 showed, they are determined by solving linear equations.

### Quadratic functions

A **quadratic function** $`f(x) = ax^2 + bx + c`$ has a parabola as its graph, with a lowest point (if $`a > 0`$) or highest point (if $`a < 0`$) called the vertex at $`x = -\frac{b}{2a}`$. Quadratics model situations with an optimum. The mean squared error of a one-parameter model is a quadratic function of the parameter, which is why training such a model has a single best answer.

### Exponential functions

An **exponential function** $`f(x) = a \cdot b^x`$ with $`b > 0`$ has the variable in the exponent. If $`b > 1`$ it models **growth**, and if $`0 < b < 1`$ it models **decay**. The special base $`e \approx 2.718`$ is the natural choice in mathematics. Exponentials grow faster than any polynomial: $`2^x`$ passes $`x^2`$ at $`x = 4`$ and never looks back (Chapter 2). In machine learning a typical use is a **learning-rate schedule** $`\eta_t = \eta_0 \cdot 0.9^t`$, which cuts the rate by $`10\%`$ each epoch. Its **half-life**, the number of epochs after which the rate has halved, solves $`0.9^t = 0.5`$, so $`t = \frac{\ln 0.5}{\ln 0.9} \approx 6.6`$ epochs. Exponentials also appear in a bad way: when the gradients of a deep network repeatedly multiply by a factor above $`1`$, they *explode*, and when the factor is below $`1`$ they *vanish*.

### Logarithmic functions

The **logarithm** is the inverse of the exponential: $`\log_b x = y`$ means $`b^y = x`$ (Chapter 2). Its graph rises quickly at first and then slowly, and it is defined only for $`x > 0`$ with a vertical asymptote at $`x = 0`$. Logarithms compress large ranges: the numbers $`1`$, $`10`$, $`100`$, $`1000`$ become $`0, 1, 2, 3`$. For this reason plots that span many orders of magnitude, such as training loss over many epochs or model size against accuracy, often use a **logarithmic axis**, on which equal steps mean equal *ratios*. Logarithms also turn products into sums, which is the reason for log-probabilities (Chapter 2) and for the entropy and cross-entropy used in information theory.

### Trigonometric functions

The functions $`\sin x`$ and $`\cos x`$ are **periodic**: they repeat every $`2\pi`$, with values between $`-1`$ and $`1`$. The general sine wave $`A \sin(\omega x + \varphi)`$ has **amplitude** $`A`$, **period** $`\frac{2\pi}{\omega}`$, and phase shift $`\varphi`$. They model anything that cycles, such as sound waves and seasonal data. Transformer models use them to tell the model where a word sits in a sentence: the **sinusoidal positional encoding** of Vaswani et al. (2017) assigns to position $`\text{pos}`$ the numbers
``` math
\sin\!\left(\frac{\text{pos}}{10000^{2i/d}}\right), \qquad \cos\!\left(\frac{\text{pos}}{10000^{2i/d}}\right), \qquad i = 0, 1, \dots,
```
where $`d`$ is the size of the encoding. Different values of $`i`$ give sines of different periods, a bit like the digits of a clock showing hours, minutes, and seconds.

### Rational functions

A **rational function** is a ratio of polynomials, such as $`f(x) = \frac{1}{x}`$. Its graph has two branches and **asymptotes**: lines that the graph approaches but never reaches. The function $`\frac{1}{x}`$ has a vertical asymptote at $`x = 0`$, where the denominator vanishes, and a horizontal asymptote at $`y = 0`$, which the graph approaches as $`x`$ becomes large in either direction.

<div id="tab:families">

| **Family** | **Formula** | **Key feature** | **Typical use in AI** |
|:---|:---|:---|:---|
| Linear | $`mx + b`$ | constant rate | linear models, scaling |
| Quadratic | $`ax^2 + bx + c`$ | vertex, one optimum | squared-error loss |
| Exponential | $`a b^x`$ | growth or decay | schedules, softmax, $`e^x`$ |
| Logarithmic | $`\log_b x`$ | slow growth, $`x > 0`$ | log-probabilities, entropy |
| Trigonometric | $`\sin x`$, $`\cos x`$ | periodic | signals, positional encoding |
| Rational | $`\frac{1}{x}`$ | asymptotes | rates, inverse relations |
| Piecewise | ReLU, $`|x|`$ | different formulas | activations, step rules |

Families of functions and where they appear.

</div>

## Graphing Functions

### From a table of values to a graph

The basic way to graph a function is to compute a table of values, plot the points, and join them with a smooth curve. For $`f(x) = x^2 - 4x + 3`$:

<div id="tab:values6">

|  $`x`$   | $`-1`$ | $`0`$ | $`1`$ | $`2`$  | $`3`$ | $`4`$ | $`5`$ |
|:--------:|:------:|:-----:|:-----:|:------:|:-----:|:-----:|:-----:|
| $`f(x)`$ | $`8`$  | $`3`$ | $`0`$ | $`-1`$ | $`0`$ | $`3`$ | $`8`$ |

A table of values for $`f(x) = x^2 - 4x + 3`$.

</div>

A table gives only some points, so choose them with care: include the points where something happens. Rather than plotting blindly, look for the key features first.

### Features to look for

- **Intercepts.** The $`y`$-intercept is $`f(0)`$, and the $`x`$-intercepts (the roots) solve $`f(x) = 0`$. For $`f(x) = x - 2`$ they are $`y = -2`$ and $`x = 2`$; for $`x^2 - 4x + 3`$ they are $`y = 3`$ and $`x = 1, 3`$ (Chapter 5).

- **Slope.** For a line through $`(x_1, y_1)`$ and $`(x_2, y_2)`$ the slope is $`m = \frac{y_2 - y_1}{x_2 - x_1}`$. The slope of $`f(x) = 2x + 1`$ is $`2`$: the function rises $`2`$ for every $`1`$ step to the right. A negative slope means the function decreases.

- **Vertex.** For a parabola the vertex is at $`x = -\frac{b}{2a}`$: here at $`x = 2`$ with $`f(2) = -1`$, the minimum value. In a cost function it is the cheapest point.

- **Increasing and decreasing.** Is the graph going up or down? The parabola above decreases for $`x < 2`$ and increases for $`x > 2`$.

- **Symmetry.** Even and odd functions are symmetric, which halves the work.

- **Asymptotes.** Lines that the graph approaches. They show where a function blows up (a vertical asymptote) or levels off (a horizontal one).

- **Domain and range.** Which inputs are allowed, and which outputs occur.

### Rate of change

For a non-linear function the slope is not constant, but we can measure the **average rate of change** between two inputs, the slope of the line (a *secant*) through the two points:
``` math
\text{average rate of change on } [a, b] = \frac{f(b) - f(a)}{b - a}.
```
For $`f(x) = x^2`$ on $`[1, 3]`$ this is $`\frac{9 - 1}{3 - 1} = 4`$. Shrink the interval and the rate settles down:
``` math
[1, 1.1]: \ \frac{1.21 - 1}{0.1} = 2.1, \qquad [1, 1.01]: \ 2.01, \qquad [1, 1.001]: \ 2.001.
```
The values approach $`2`$, the **slope of the graph at the point** $`x = 1`$. This idea, taking the interval to zero, is the *derivative* of calculus, which is the central tool of training: gradient descent follows the slope of the loss function downhill.

> **AI Connection: Graphs as debugging tools**
>
> There are two kinds of graphs of loss functions, and they are easy to confuse. A **loss curve** plots the loss against the training step (or epoch): it shows whether training is converging, has stalled, or is unstable, and a healthy curve often decays roughly like a decaying exponential. A **loss landscape** plots the loss against the model’s parameters, as in the parabola $`L(w)`$ of Chapter 5; its minima are what training seeks. The phrase “stuck in a local minimum” refers to the second kind of graph. A flat loss curve may or may not mean the optimizer is in a local minimum, so look at both.

## Function Transformations

Many graphs are obtained from a simple one by shifting, stretching, or flipping. If $`f`$ is the basic function, then
``` math
g(x) = a\, f\bigl(b(x - h)\bigr) + k
```
is a transformed version, and each of the four parameters has a separate geometric meaning:

- $`k`$ shifts the graph **up** by $`k`$ (down if $`k < 0`$): this changes the *output*.

- $`h`$ shifts the graph **right** by $`h`$ (left if $`h < 0`$): this changes the *input*, and, as many students find surprising, $`x - h`$ moves the graph in the direction of $`+h`$.

- $`a`$ **stretches** the graph vertically by the factor $`|a|`$ (compresses it if $`|a| < 1`$), and reflects it in the $`x`$-axis if $`a < 0`$.

- $`b`$ **compresses** the graph horizontally by the factor $`|b|`$ (stretches it if $`|b| < 1`$), and reflects it in the $`y`$-axis if $`b < 0`$.

For $`f(x) = x^2`$: the graph of $`(x - 2)^2 + 3`$ is the parabola moved right by $`2`$ and up by $`3`$, with vertex $`(2, 3)`$. The graph of $`0.5\,x^2`$ is wider (slower growth), and $`-x^2`$ is flipped upside down, from a “smile” to a “frown” (Figure <a href="#fig:transform" data-reference-type="ref" data-reference="fig:transform">6.5</a>).

<figure id="fig:transform" data-latex-placement="H">
<p>*[Figure omitted in the Markdown version; see the PDF.]*</p>
<figcaption>Transformations of <span class="math inline"><em>y</em> = <em>x</em><sup>2</sup></span>: a shift (red), a vertical compression (green), and a reflection (orange).</figcaption>
</figure>

> **Example: A transformed parabola**
>
> Describe $`g(x) = -2(x - 1)^2 + 3`$. Starting from $`x^2`$: shift right by $`1`$, stretch vertically by $`2`$, reflect in the $`x`$-axis (because of the minus sign), and shift up by $`3`$. The vertex is therefore $`(1, 3)`$ and, because of the reflection, it is a *maximum*. Values: $`g(0) = -2 + 3 = 1`$ and $`g(2) = 1`$, which are symmetric about $`x = 1`$. The roots solve $`(x - 1)^2 = 1.5`$, so $`x = 1 \pm \sqrt{1.5} \approx 2.22`$ and $`-0.22`$.

> **Common Pitfall: Shifts go the “wrong” way**
>
> The graph of $`f(x - 2)`$ is shifted to the *right*, even though a minus sign appears, and $`f(x + 3)`$ moves to the *left*. Think of it this way: for $`f(x - 2)`$ to see the value that $`f`$ had at $`0`$, we need $`x = 2`$. Also, order matters when several transformations are combined: scale first, then shift, as in $`a\,f(b(x - h)) + k`$.

> **AI Connection: Transformations hidden in AI formulas**
>
> Four familiar AI operations are transformations of a base function.
>
> - **Steepness.** The function $`\sigma(kx)`$ is the sigmoid compressed horizontally by the factor $`k`$: at $`x = 1`$, $`\sigma(0.5\cdot 1) = 0.62`$, $`\sigma(1) = 0.73`$, and $`\sigma(4) = 0.98`$. For very large $`k`$ it approaches the step function.
>
> - **Relation between tanh and sigmoid.** $`\tanh x = 2\sigma(2x) - 1`$: the sigmoid compressed by $`2`$, stretched vertically by $`2`$, and shifted down by $`1`$ (see Exercise 26). So $`\tanh`$ is a rescaled sigmoid with range $`(-1, 1)`$.
>
> - **Standardization.** $`z = \frac{x - \mu}{\sigma}`$ is a shift followed by a scaling, a linear function of $`x`$; its inverse is $`x = \sigma z + \mu`$.
>
> - **Softmax temperature.** Dividing the scores by a temperature $`T`$ before the softmax is a horizontal scaling. For scores $`(2, 1, 0)`$ the probabilities are $`(0.67, 0.24, 0.09)`$ at $`T = 1`$, a sharper $`(0.87, 0.12, 0.02)`$ at $`T = 0.5`$, and a flatter $`(0.51, 0.31, 0.19)`$ at $`T = 2`$. As $`T \to 0`$ the largest score takes all the probability, and as $`T \to \infty`$ the distribution becomes uniform.
>
> The leaky ReLU, by contrast, is a different piecewise function, not a transformation of the ReLU: it has a new slope on one side.

## Applications in AI

### Activation functions

An **activation function** is applied to a neuron’s weighted sum $`z`$. Because it is nonlinear it lets networks represent complicated functions (Section 6.2). The main ones are compared in Figure <a href="#fig:activations" data-reference-type="ref" data-reference="fig:activations">6.6</a> and Table <a href="#tab:activations" data-reference-type="ref" data-reference="tab:activations">6.3</a>.

<figure id="fig:activations" data-latex-placement="H">
<p>*[Figure omitted in the Markdown version; see the PDF.]*</p>
<figcaption>Four activation functions.</figcaption>
</figure>

<div id="tab:activations">

| **Function** | **Formula** | **Range** | **Notes** |
|:---|:---|:---|:---|
| Sigmoid | $`\frac{1}{1 + e^{-z}}`$ | $`(0, 1)`$ | probabilities; saturates |
| Tanh | $`\frac{e^z - e^{-z}}{e^z + e^{-z}}`$ | $`(-1, 1)`$ | centered at $`0`$; saturates |
| ReLU | $`\max(0, z)`$ | $`[0, \infty)`$ | simple; zero output for $`z < 0`$ |
| Leaky ReLU | $`z`$ if $`z > 0`$, else $`\alpha z`$ | $`(-\infty, \infty)`$ | small slope for $`z < 0`$ |

Common activation functions.

</div>

##### Saturation.

The slope of the sigmoid is largest at $`z = 0`$, where it is $`0.25`$ (the average rate of change over $`[-0.1, 0.1]`$ is $`0.2498`$), and it shrinks quickly: $`0.105`$ at $`z = 2`$, $`0.018`$ at $`z = 4`$, and $`0.0025`$ at $`z = 6`$. In the flat regions the function is said to *saturate*: a large change of the input barely changes the output, so the learning signal, which is proportional to the slope, nearly vanishes. The ReLU does not saturate for positive $`z`$, since its slope is $`1`$ there, but for negative $`z`$ both its output and its slope are $`0`$, so a neuron whose inputs are always negative can stop learning (a “dead” ReLU). The leaky ReLU keeps a small slope there for exactly this reason.

### Loss functions as functions of the prediction

A loss function turns the model’s mistakes into a number that training minimizes. The squared error $`(y - \hat{y})^2`$ is a quadratic function of the error, a parabola with its minimum at zero error. For classification the standard loss is the **cross-entropy**: when the model assigns probability $`p`$ to the true class, the loss is $`-\ln p`$. This is a logarithmic function with a vertical asymptote at $`p = 0`$ (Figure <a href="#fig:xent" data-reference-type="ref" data-reference="fig:xent">6.7</a>). Its values are
``` math
p = 0.9: \ 0.105, \qquad p = 0.5: \ 0.693, \qquad p = 0.1: \ 2.303, \qquad p = 0.01: \ 4.605.
```
A confident correct answer costs almost nothing, while a confident wrong answer (a very small $`p`$ for the true class) is punished heavily without bound. That asymptote is why overconfident models are penalized, and it is also why numerical code must keep $`p`$ away from exactly $`0`$, where the logarithm is undefined.

<figure id="fig:xent" data-latex-placement="H">
<p>*[Figure omitted in the Markdown version; see the PDF.]*</p>
<figcaption>The cross-entropy loss <span class="math inline">−ln <em>p</em></span> approaches infinity as <span class="math inline"><em>p</em> → 0</span>.</figcaption>
</figure>

### Probability density functions

A **probability density function** (PDF) describes how likely values of a continuous quantity are. The Gaussian (normal) density,
``` math
f(x) = \frac{1}{\sigma\sqrt{2\pi}}\, e^{-\frac{(x - \mu)^2}{2\sigma^2}},
```
is a transformation of the basic bell curve $`e^{-x^2/2}`$: $`\mu`$ shifts it horizontally and $`\sigma`$ stretches it. Gaussian naive Bayes uses one such function per feature and class. A density value is *not* a probability. The area under the curve over an interval is a probability, and the density at a point can exceed $`1`$: the peak height is $`\frac{1}{\sigma\sqrt{2\pi}}`$, equal to $`0.399`$ for $`\sigma = 1`$ and $`3.99`$ for $`\sigma = 0.1`$. For the standard normal distribution the area between $`-1`$ and $`1`$ is $`0.683`$.

### Why depth needs nonlinearity: XOR revisited

In Chapter 1 we saw that no single neuron computes XOR. Two layers with the ReLU activation do. Let the hidden units be $`h_1 = \text{ReLU}(x_1 + x_2)`$ and $`h_2 = \text{ReLU}(x_1 + x_2 - 1)`$, and the output $`y = h_1 - 2h_2`$. Then:
``` math
(0,0) \mapsto 0 - 0 = 0, \quad (1,0) \mapsto 1 - 0 = 1, \quad (0,1) \mapsto 1 - 0 = 1, \quad (1,1) \mapsto 2 - 2 \cdot 1 = 0.
```
The network computes XOR. The key is the kink of the ReLU at $`z = 0`$: composing and adding such bent functions can build arbitrary piecewise-linear shapes, while linear pieces alone cannot.

## Code Lab: Functions and Graphs in Python

This lab turns the chapter into running code. You need Python 3.10 or newer, NumPy, and Matplotlib. The complete scripts (`lab1_functions.py` to `lab4_activations_losses.py`) and a Jupyter notebook are in the companion repository, in the folder `ch06_functions_graphs/`. Predict each output before you run the code.

### Lab 1: Functions, composition, and inverses

    import math

    def is_function(pairs):
        seen = {}
        for x, y in pairs:
            if x in seen and seen[x] != y:       # same input, different output
                return False
            seen[x] = y
        return True

    print(is_function([(0, 1), (0, -1), (1, 0)]))            # False  (the circle)
    print(is_function([(x, x * x) for x in range(-2, 3)]))   # True   (y = x^2)

    def compose(*fs):                       # compose(f, g)(x) = f(g(x))
        def composed(x):
            for f in reversed(fs):
                x = f(x)
            return x
        return composed

    f = lambda x: 2 * x + 1
    g = lambda x: x ** 2
    print(compose(f, g)(2), compose(g, f)(2))                # 9 25: order matters
    print(compose(lambda x: 3 * x - 2, f)(5), 6 * 5 + 1)     # 31 31: still linear

Domains show up as errors, and inverse pairs undo each other:

    def in_domain(f, x):
        try:
            f(x)
            return True
        except (ValueError, ZeroDivisionError):
            return False

    print([x for x in (-2, 0, 2, 3) if not in_domain(lambda x: math.sqrt(x - 2), x)])
    # [-2, 0]
    print([x for x in (-2, 0, 2, 3) if not in_domain(lambda x: 1 / (x - 3), x)])
    # [3]

    sigmoid = lambda x: 1 / (1 + math.exp(-x))
    logit = lambda p: math.log(p / (1 - p))
    print(round(logit(sigmoid(1.3)), 10))                    # 1.3
    print(all(abs(sigmoid(-x) - (1 - sigmoid(x))) < 1e-12 for x in (0.5, 1, 2)))
    # True

### Lab 2: Plotting

Plotting is the most direct way to understand a function. The repository script draws four figures: the function gallery of Figure <a href="#fig:gallery" data-reference-type="ref" data-reference="fig:gallery">6.4</a>, the transformations, an inverse pair, and the activation functions. The core pattern is always the same:

    import numpy as np
    import matplotlib.pyplot as plt

    x = np.linspace(-4, 6, 400)                # 400 points between -4 and 6
    fig, ax = plt.subplots(figsize=(6, 4.5))
    ax.plot(x, x ** 2, label="$x^2$")
    ax.plot(x, (x - 2) ** 2 + 3, label="$(x-2)^2 + 3$")
    ax.plot(x, 0.5 * x ** 2, label="$0.5\\,x^2$")
    ax.plot(x, -x ** 2, label="$-x^2$")
    ax.set_ylim(-12, 25)
    ax.legend()
    ax.grid(alpha=0.3)
    plt.show()                                 # or fig.savefig("transformations.png")

Two practical points: functions such as $`\frac{1}{x}`$ must be plotted in two pieces, one on each side of the asymptote, otherwise Matplotlib draws a misleading line joining the two branches; and the number of sample points must be large enough to show the curve’s bends (a sine wave plotted with $`10`$ points looks like a polygon).

### Lab 3: Transformations and rates of change

    def transform(f, a=1.0, b=1.0, h=0.0, k=0.0):
        return lambda x: a * f(b * (x - h)) + k       # a f(b(x - h)) + k

    sq = lambda x: x ** 2
    g = transform(sq, a=-2, h=1, k=3)                  # -2(x - 1)^2 + 3
    print(g(0), g(1), g(2))                            # 1.0 3.0 1.0

    def average_rate(f, a, b):
        return (f(b) - f(a)) / (b - a)

    for a, b in ((1, 3), (1, 1.1), (1, 1.01), (1, 1.001)):
        print(average_rate(sq, a, b))                  # 4.0 2.1 2.01 2.001

The average rates settle at $`2`$, the slope of $`x^2`$ at $`x = 1`$. The same recipe applied to the sigmoid explains saturation, and the temperature of a softmax is a horizontal scaling:

    slope_at = lambda f, x, h=1e-6: (f(x + h) - f(x - h)) / (2 * h)
    print([round(slope_at(sigmoid, x), 4) for x in (0, 2, 4, 6)])
    # [0.25, 0.105, 0.0177, 0.0025]    the slope vanishes: saturation

    def softmax_temperature(logits, T=1.0):
        z = np.asarray(logits, dtype=float) / T
        e = np.exp(z - z.max())
        return e / e.sum()

    for T in (0.5, 1, 2):
        print(T, np.round(softmax_temperature([2, 1, 0], T), 4))
    # 0.5 [0.8668 0.1173 0.0159]
    # 1   [0.6652 0.2447 0.09  ]
    # 2   [0.5065 0.3072 0.1863]

### Lab 4: Functions in AI

    relu = lambda x: np.maximum(0, x)
    leaky = lambda x, s=0.01: np.where(x > 0, x, s * x)
    xs = np.array([-3.0, -1.0, 0.0, 1.0, 3.0])
    print(relu(xs), leaky(xs))     # [0. 0. 0. 1. 3.]  [-0.03 -0.01 0. 1. 3.]

    for p in (0.9, 0.5, 0.1, 0.01):
        print(p, round(-math.log(p), 4))     # 0.1054  0.6931  2.3026  4.6052

    def gauss(x, mu=0, s=1):
        return math.exp(-(x - mu) ** 2 / (2 * s ** 2)) / (s * math.sqrt(2 * math.pi))
    print(round(gauss(0), 4), round(gauss(0, 0, 0.1), 4))   # 0.3989 3.9894 (above 1!)
    print(round(math.erf(1 / math.sqrt(2)), 4))             # 0.6827 = P(-1 < x < 1)

    for a, b in ((0, 0), (1, 0), (0, 1), (1, 1)):           # the XOR network
        h1, h2 = relu(a + b), relu(a + b - 1)
        print((a, b), int(h1 - 2 * h2))                     # 0 1 1 0

> **AI Connection: What the lab shows**
>
> Composition order matters, linear layers collapse into one, a domain restriction is an error waiting to happen, the slope of a function (not just its value) decides how fast a model can learn, and a loss with an asymptote punishes confident mistakes without limit. Plotting a function before using it is a cheap, reliable check on all of these.

### Lab exercises

1.  **(Basic)** Write `compose(*fs)` so that `compose(f, g, h)(x)` equals `f(g(h(x)))`. What should `compose()` with no arguments return?

2.  **(Basic)** Write `is_function(pairs)` for a relation given as a collection of $`(x, y)`$ pairs. Test it on points of a circle and of a parabola.

3.  **(Applied)** Write `average_rate(f, a, b)` and `slope_at(f, x, h)`. Check that the slope of $`x^2`$ at $`1`$ is $`2`$ and the slope of the sigmoid at $`0`$ is $`0.25`$. What happens if $`h`$ is made extremely small, such as $`10^{-15}`$? (Think of Chapter 1.)

4.  **(Applied)** Write `numeric_inverse(f, y, lo, hi)` for an increasing function using bisection, and use it to invert the sigmoid. Compare the result with the logit.

5.  **(Coding)** Write a numerically stable `softmax_temperature(logits, T)` and verify that it is nearly uniform for $`T = 1000`$, nearly one-hot for $`T = 0.01`$, and works for logits near $`1000`$.

6.  **(Challenge)** Write `transform(f, a, b, h, k)` returning $`a\,f(b(x - h)) + k`$. Use it to build $`a(x - h)^2 + k`$ from $`x^2`$, and verify numerically on a fine grid that its vertex is $`(h, k)`$. Then plot the activation functions of Section 6.6 together with the sigmoid transformed to reproduce $`\tanh`$.

## Common Mistakes to Avoid

1.  **Confusing a relation with a function.** A circle is not $`y = f(x)`$; check the vertical line test.

2.  **Ignoring the domain.** $`\ln(0)`$, $`\sqrt{-1}`$, and $`\frac{1}{0}`$ are undefined; in code they raise errors or produce `nan` and `inf`.

3.  **Composing in the wrong order.** $`f(g(x))`$ and $`g(f(x))`$ are generally different.

4.  **Writing $`f^{-1}`$ for the reciprocal.** $`f^{-1}(x)`$ is the inverse function, not $`\frac{1}{f(x)}`$.

5.  **Shifting in the wrong direction.** $`f(x - 2)`$ moves right and $`f(x + 3)`$ moves left.

6.  **Applying transformations in the wrong order.** Scale first, then shift: $`a f(b(x - h)) + k`$.

7.  **Joining the branches of $`1/x`$** (or any function with an asymptote) in a plot.

8.  **Treating a density as a probability.** A density can exceed $`1`$; areas under it are probabilities.

9.  **Confusing loss curves with loss landscapes.** One plots the loss over time, the other over parameters.

10. **Assuming a deep network of linear layers can model nonlinear behavior.** Without nonlinear activations it collapses to a single linear function.

## Summary

A function assigns to each input in its domain exactly one output, and this can be checked on a graph by the vertical line test. Functions can be composed (the order matters) and, when one-to-one, inverted; their graphs are mirror images in the line $`y = x`$. The main families are linear (constant rate), quadratic (a vertex), exponential (growth or decay), logarithmic (the inverse of the exponential, compressing large ranges), trigonometric (periodic), rational (asymptotes), and piecewise (different formulas on different parts). To graph a function we compute a table of values and read off the intercepts, slope, vertex, symmetry, asymptotes, and rates of change. The expression $`a f(b(x - h)) + k`$ shifts, scales, and reflects a graph, and such transformations are hidden in the sigmoid with steepness $`k`$, in $`\tanh = 2\sigma(2x) - 1`$, in standardization, and in the softmax temperature.

In AI, models are compositions of functions, activation functions provide the nonlinearity without which depth would be useless, the slope of a function determines how fast learning proceeds (and why saturation stalls it), cross-entropy is a logarithmic loss with an asymptote, and densities are functions whose areas, not heights, are probabilities. Plotting a function before using it is one of the cheapest ways to avoid mistakes.

The next chapter develops the algebraic manipulations that let us rewrite such expressions in useful forms.

### Key terms

function, domain, codomain, range, vertical line test, piecewise function, composition, inverse function, one-to-one, even and odd functions; linear, quadratic, exponential, logarithmic, trigonometric, rational functions; slope, intercept, vertex, asymptote, increasing and decreasing, average rate of change; transformation (shift, scaling, reflection); activation function, saturation, ReLU, leaky ReLU, loss function, cross-entropy, probability density function, temperature, positional encoding.

## Exercises

1.  Evaluate $`f(x) = 3x^2 - 2x + 1`$ at $`x = -1`$, $`0`$, and $`2`$.

2.  Find the domain of $`\sqrt{x - 2}`$, $`\frac{1}{x - 3}`$, $`\ln(x + 1)`$, $`\sqrt{4 - x^2}`$, and $`\frac{1}{x^2 - 4}`$.

3.  Which of these relations are functions of $`x`$? (a) $`\{(1,2), (2,3), (3,2)\}`$; (b) $`\{(1,2), (1,3)\}`$; (c) $`x^2 + y = 4`$; (d) $`x = y^2`$.

4.  With $`f(x) = 2x + 1`$ and $`g(x) = x^2`$, compute $`f(g(3))`$, $`g(f(3))`$, and $`f(f(1))`$.

5.  Find the formulas for $`f(g(x))`$ and $`g(f(x))`$ for the functions of Exercise 4.

6.  Find the inverse of $`f(x) = 2x + 3`$, of $`f(x) = x^3`$, and of $`f(x) = 5 - \frac{x}{2}`$.

7.  Why does $`f(x) = x^2`$ have no inverse on all of $`\mathbb{R}`$? How can its domain be restricted to obtain one?

8.  Classify as even, odd, or neither: $`x^4 - x^2`$, $`x^3 + x`$, $`x^2 + x`$, $`\sin x`$, $`\cos x`$, and $`\sigma(x) - \frac{1}{2}`$.

9.  Evaluate $`f(x) = |x - 2|`$ at $`0`$, $`2`$, and $`5`$. Compute $`\text{ReLU}(-3)`$, $`\text{ReLU}(4)`$, and the leaky ReLU with slope $`0.1`$ at $`-3`$.

10. Find the linear function through $`(1, 3)`$ and $`(4, 9)`$.

11. A learning rate follows $`\eta_t = 0.1 \cdot 0.9^t`$. Compute $`\eta_{10}`$ and the half-life in epochs.

12. Compute $`\log_2 32`$, $`\log_{10} 0.01`$, and $`\ln e^4`$, and solve $`2^x = 50`$.

13. What are the period of $`\sin(3x)`$ and the amplitude of $`2\sin x`$? Compute the positional-encoding pair $`\sin(1)`$, $`\cos(1)`$ for $`\text{pos} = 1`$, $`i = 0`$.

14. For $`f(x) = x^2 - 4x + 3`$ find the $`y`$-intercept, the $`x`$-intercepts, the vertex, the axis of symmetry, and the range.

15. Compute the average rate of change of $`x^2`$ on $`[1, 3]`$ and on $`[1, 1.1]`$. What does it approach?

16. Describe $`f(x) = -2(x - 1)^2 + 3`$ as a transformation of $`x^2`$. Give its vertex and its roots.

17. Write the equation of $`x^2`$ shifted $`3`$ units left and $`2`$ units down, and give its vertex.

18. Compute $`\sigma(0.5)`$, $`\sigma(1)`$, and $`\sigma(4)`$. Which of $`\sigma(0.5x)`$, $`\sigma(x)`$, $`\sigma(4x)`$ is steepest at the origin? Verify $`\tanh(1) = 2\sigma(2) - 1`$ numerically.

19. Compute the softmax of $`(2, 1, 0)`$ at $`T = 1`$, $`T = 0.5`$, and $`T = 2`$. What happens as $`T \to 0`$ and $`T \to \infty`$?

20. Write the standardization $`z = \frac{x - 50}{10}`$ in the form $`z = ax + b`$ and find the inverse function.

21. Compute the cross-entropy loss $`-\ln p`$ for $`p = 0.8`$, $`0.2`$, and $`0.001`$. How much larger is the loss for $`p = 0.001`$ than for $`p = 0.2`$?

22. The slope of the sigmoid is about $`0.25`$ at $`z = 0`$ and about $`0.018`$ at $`z = 4`$. Explain why a saturated sigmoid slows learning.

23. Let $`f(x) = 3x + 1`$ and $`g(x) = -2x + 4`$. Find $`g(f(x))`$ and explain why stacking the two layers adds no expressive power.

24. Verify that the network $`h_1 = \text{ReLU}(a + b)`$, $`h_2 = \text{ReLU}(a + b - 1)`$, $`y = h_1 - 2h_2`$ computes XOR on all four inputs.

25. Compute the peak height of the Gaussian density for $`\sigma = 0.5`$ and $`\sigma = 0.05`$. Why can a density exceed $`1`$?

26. **Challenge.** Prove that $`\tanh x = 2\sigma(2x) - 1`$ where $`\sigma(x) = \frac{1}{1 + e^{-x}}`$.

### Answers to exercises

1.  $`f(-1) = 3 + 2 + 1 = 6`$; $`f(0) = 1`$; $`f(2) = 12 - 4 + 1 = 9`$.

2.  $`\sqrt{x - 2}`$: $`x \ge 2`$. $`\frac{1}{x - 3}`$: $`x \neq 3`$. $`\ln(x + 1)`$: $`x > -1`$. $`\sqrt{4 - x^2}`$: $`-2 \le x \le 2`$. $`\frac{1}{x^2 - 4}`$: $`x \neq 2`$ and $`x \neq -2`$.

3.  \(a\) Yes. (b) No: $`x = 1`$ has two outputs. (c) Yes: $`y = 4 - x^2`$. (d) No: $`x = 4`$ gives $`y = \pm 2`$.

4.  $`f(g(3)) = f(9) = 19`$; $`g(f(3)) = g(7) = 49`$; $`f(f(1)) = f(3) = 7`$.

5.  $`f(g(x)) = 2x^2 + 1`$; $`g(f(x)) = (2x + 1)^2 = 4x^2 + 4x + 1`$.

6.  $`f^{-1}(x) = \frac{x - 3}{2}`$; $`f^{-1}(x) = \sqrt[3]{x}`$; from $`y = 5 - \frac{x}{2}`$ we get $`x = 10 - 2y`$, so $`f^{-1}(x) = 10 - 2x`$.

7.  Because $`f(-a) = f(a)`$, two inputs give the same output, so the function is not one-to-one. Restricting to $`x \ge 0`$ (or to $`x \le 0`$) makes it one-to-one, with inverse $`\sqrt{x}`$ (or $`-\sqrt{x}`$).

8.  $`x^4 - x^2`$: even. $`x^3 + x`$: odd. $`x^2 + x`$: neither. $`\sin x`$: odd. $`\cos x`$: even. $`\sigma(x) - \frac{1}{2}`$: odd, because $`\sigma(-x) - \frac{1}{2} = \frac{1}{2} - \sigma(x)`$.

9.  $`|0 - 2| = 2`$, $`|2 - 2| = 0`$, $`|5 - 2| = 3`$. $`\text{ReLU}(-3) = 0`$, $`\text{ReLU}(4) = 4`$, leaky: $`0.1 \cdot (-3) = -0.3`$.

10. Slope $`\frac{9 - 3}{4 - 1} = 2`$; $`3 = 2 \cdot 1 + b`$ gives $`b = 1`$: $`f(x) = 2x + 1`$.

11. $`\eta_{10} = 0.1 \cdot 0.9^{10} \approx 0.1 \cdot 0.3487 = 0.0349`$. Half-life $`\frac{\ln 0.5}{\ln 0.9} \approx 6.58`$ epochs.

12. $`\log_2 32 = 5`$; $`\log_{10} 0.01 = -2`$; $`\ln e^4 = 4`$; $`x = \log_2 50 = \frac{\ln 50}{\ln 2} \approx 5.64`$.

13. Period $`\frac{2\pi}{3}`$; amplitude $`2`$; $`\sin 1 \approx 0.8415`$ and $`\cos 1 \approx 0.5403`$.

14. $`y`$-intercept $`f(0) = 3`$; $`x`$-intercepts $`1`$ and $`3`$; vertex $`(2, -1)`$; axis of symmetry $`x = 2`$; range $`y \ge -1`$.

15. $`\frac{9 - 1}{3 - 1} = 4`$; $`\frac{1.21 - 1}{0.1} = 2.1`$. As the interval shrinks the rate approaches $`2`$.

16. Shift right $`1`$, stretch vertically by $`2`$, reflect in the $`x`$-axis, shift up $`3`$. The vertex is $`(1, 3)`$, a maximum. The roots are $`x = 1 \pm \sqrt{1.5} \approx 2.22`$ and $`-0.22`$.

17. $`y = (x + 3)^2 - 2`$, with vertex $`(-3, -2)`$.

18. $`\sigma(0.5) \approx 0.622`$, $`\sigma(1) \approx 0.731`$, $`\sigma(4) \approx 0.982`$. The function $`\sigma(4x)`$ is steepest at the origin (slope $`4 \cdot 0.25 = 1`$). $`\tanh 1 \approx 0.7616`$ and $`2\sigma(2) - 1 = 2 \cdot 0.8808 - 1 = 0.7616`$.

19. $`T = 1`$: $`(0.665, 0.245, 0.090)`$. $`T = 0.5`$: $`(0.867, 0.117, 0.016)`$. $`T = 2`$: $`(0.507, 0.307, 0.186)`$. As $`T \to 0`$ the largest logit takes all the probability (one-hot); as $`T \to \infty`$ the distribution becomes uniform.

20. $`z = 0.1x - 5`$; solving for $`x`$ gives $`x = 10z + 50`$.

21. $`-\ln 0.8 \approx 0.223`$; $`-\ln 0.2 \approx 1.609`$; $`-\ln 0.001 \approx 6.908`$. The last is about $`4.3`$ times the loss for $`p = 0.2`$ ($`6.908 / 1.609`$).

22. Learning follows the slope of the function. At $`z = 4`$ the slope is about $`0.018`$, roughly $`14`$ times smaller than at $`0`$, so the signal that adjusts the weights is tiny and training is very slow; at larger $`|z|`$ it is even smaller.

23. $`g(f(x)) = -2(3x + 1) + 4 = -6x + 2`$, again linear. The two layers together equal one linear layer, so the extra layer adds no expressive power.

24. $`(0,0)`$: $`h_1 = 0`$, $`h_2 = 0`$, $`y = 0`$. $`(1,0)`$: $`h_1 = 1`$, $`h_2 = 0`$, $`y = 1`$. $`(0,1)`$: $`y = 1`$. $`(1,1)`$: $`h_1 = 2`$, $`h_2 = 1`$, $`y = 2 - 2 = 0`$. This is XOR.

25. $`\frac{1}{\sigma\sqrt{2\pi}}`$: for $`\sigma = 0.5`$ the peak is $`0.798`$, and for $`\sigma = 0.05`$ it is $`7.98`$. A density only has to have total area $`1`$; if the curve is narrow, it must be tall, so heights above $`1`$ are normal.

26. $`2\sigma(2x) - 1 = \frac{2}{1 + e^{-2x}} - 1 = \frac{2 - 1 - e^{-2x}}{1 + e^{-2x}} = \frac{1 - e^{-2x}}{1 + e^{-2x}}`$. Multiplying the numerator and denominator by $`e^{x}`$ gives $`\frac{e^{x} - e^{-x}}{e^{x} + e^{-x}} = \tanh x`$.

## References

- Stewart, J. (2015). *Precalculus: Mathematics for Calculus*. Cengage Learning.

- Larson, R., and Hostetler, R. P. (2013). *Precalculus with Limits*. Cengage Learning.

- Anton, H., Bivens, I., and Davis, S. (2013). *Calculus: Early Transcendentals*. Wiley.

- Goodfellow, I., Bengio, Y., and Courville, A. (2016). *Deep Learning*, Chapters 3 and 6. MIT Press.

- Vaswani, A., et al. (2017). Attention is all you need. *Advances in Neural Information Processing Systems*, 30.

- Hunter, J. D. (2007). Matplotlib: A 2D graphics environment. *Computing in Science & Engineering*, 9(3), 90–95.

# Basic Algebraic Manipulations

## Introduction

Chapter 5 introduced variables, expressions, and equations. This chapter is about *technique*: the moves that turn one expression into an equivalent, more useful one. We expand products, factor sums, simplify fractions of expressions, solve equations that are not linear, and solve inequalities. Each move changes how an expression looks without changing what it means, and the skill lies in choosing the form that makes the next step easy. An expression written as a product shows where it is zero; written as a sum, it shows how it behaves for large inputs; written with a common denominator, it can be added to others.

These manipulations are not just exercises. Derivations in machine learning are chains of them. Completing a square turns a least-squares problem into a one-line formula. Expanding a squared distance turns a slow double loop into one matrix product. Rewriting the sigmoid in an equivalent form prevents an overflow. Rearranging a formula for the variance can make a program return a negative variance. This chapter teaches the moves and the care they require.

### Why start here?

Most algebra errors are not arithmetic mistakes but *illegal moves*: canceling a term instead of a factor, squaring both sides and forgetting to check the answers, or flipping an inequality at the wrong time. Why is $`\frac{x + 3}{3}`$ not equal to $`x`$? Why can squaring both sides of an equation create solutions that do not exist? Why does a formula that is correct on paper return nonsense on a computer? The answers are in this chapter.

### What you will learn

By the end of this chapter you should be able to:

- expand products using the distributive law and the special product formulas, and use them for mental arithmetic;

- simplify expressions with exponents, radicals, and fractions of polynomials, and state when a simplification is valid;

- solve rational, radical, and “quadratic-in-form” equations, and detect extraneous solutions;

- factor by common factors, grouping, trinomial patterns, and special forms, and use factoring to solve equations and simplify fractions;

- solve linear, compound, quadratic, and rational inequalities and write answers in interval notation;

- apply these moves to AI computations: least squares, distance matrices, variance, stable logarithms of probabilities, and classifier constraints, and implement them in Python.

### How to read this chapter

The conventions are as before: blue boxes for definitions, gray for examples, green for AI connections, red for pitfalls. The chapter contains its own **code lab** (Section 7.8) with scripts and a notebook in the companion repository, and ends with exercises with answers.

## Expressions and Special Products

Two expressions are **equivalent** if they have the same value for every allowed input. Manipulation means replacing an expression with an equivalent one. The basic tools are the laws of Chapter 2: commutativity, associativity, and above all the **distributive law** $`a(b + c) = ab + ac`$.

### Expanding products

To multiply two sums, multiply *every* term of the first by *every* term of the second and add the results. For two binomials this is sometimes remembered as FOIL (first, outer, inner, last):
``` math
(2x + 3)(x - 4) = 2x \cdot x + 2x \cdot (-4) + 3 \cdot x + 3 \cdot (-4) = 2x^2 - 8x + 3x - 12 = 2x^2 - 5x - 12.
```
Mistakes arise from signs and from forgetting a term, so it is wise to check the result at one value: for $`x = 1`$ the left side is $`5 \cdot (-3) = -15`$ and the right side is $`2 - 5 - 12 = -15`$.

### Special products

A few products occur so often that they are worth memorizing.

<div id="tab:specialproducts">

| **Name**               | **Formula**                                 |
|:-----------------------|:--------------------------------------------|
| Square of a sum        | $`(a + b)^2 = a^2 + 2ab + b^2`$             |
| Square of a difference | $`(a - b)^2 = a^2 - 2ab + b^2`$             |
| Difference of squares  | $`(a + b)(a - b) = a^2 - b^2`$              |
| Cube of a sum          | $`(a + b)^3 = a^3 + 3a^2 b + 3a b^2 + b^3`$ |
| Cube of a difference   | $`(a - b)^3 = a^3 - 3a^2 b + 3a b^2 - b^3`$ |

The special products.

</div>

The square of a sum has a picture (Figure <a href="#fig:squaresum" data-reference-type="ref" data-reference="fig:squaresum">7.1</a>): a square of side $`a + b`$ is made of a square of area $`a^2`$, a square of area $`b^2`$, and two rectangles of area $`ab`$. The “middle term” $`2ab`$ is exactly what the wrong formula $`(a + b)^2 = a^2 + b^2`$ forgets. The coefficients of the cube, $`1, 3, 3, 1`$, are a row of **Pascal’s triangle**; the row for the fifth power is $`1, 5, 10, 10, 5, 1`$, and in general the coefficients of $`(a + b)^n`$ are the binomial coefficients $`\binom{n}{k}`$.

<figure id="fig:squaresum" data-latex-placement="H">
<p>*[Figure omitted in the Markdown version; see the PDF.]*</p>
<figcaption><span class="math inline">(<em>a</em> + <em>b</em>)<sup>2</sup> = <em>a</em><sup>2</sup> + 2<em>a</em><em>b</em> + <em>b</em><sup>2</sup></span> as the area of a square of side <span class="math inline"><em>a</em> + <em>b</em></span>.</figcaption>
</figure>

> **Example: Mental arithmetic**
>
> \(a\) $`103^2 = (100 + 3)^2 = 10000 + 600 + 9 = 10609`$.\
> (b) $`99 \times 101 = (100 - 1)(100 + 1) = 100^2 - 1 = 9999`$.\
> (c) $`47 \times 53 = (50 - 3)(50 + 3) = 2500 - 9 = 2491`$.\
> (d) $`(x + 2)^3 = x^3 + 6x^2 + 12x + 8`$.

> **Common Pitfall: Powers do not distribute over sums**
>
> $`(a + b)^2 \neq a^2 + b^2`$ and $`\sqrt{a^2 + b^2} \neq a + b`$. A single numerical check exposes the mistake: with $`a = 3`$ and $`b = 4`$, $`(a + b)^2 = 49`$ but $`a^2 + b^2 = 25`$, and $`\sqrt{a^2 + b^2} = 5`$ but $`a + b = 7`$.

## Simplifying Expressions

### Exponents

The rules of exponents from Chapter 2 work for variables as well: $`x^m x^n = x^{m+n}`$, $`\frac{x^m}{x^n} = x^{m-n}`$, $`(x^m)^n = x^{mn}`$, $`(xy)^n = x^n y^n`$, and $`x^{-n} = \frac{1}{x^n}`$. For example,
``` math
(2x^3)(4x^2) = 8x^5, \qquad \frac{6x^4y^2}{3x^2y} = 2x^2y, \qquad (3x^2)^3 = 27x^6, \qquad x^{-2}y = \frac{y}{x^2}.
```
Notice that the exponent applies only to what is immediately to its left, so $`(3x^2)^3`$ cubes the $`3`$ as well, while $`3x^2`$ does not.

### Radicals

A square root satisfies $`\sqrt{ab} = \sqrt{a}\sqrt{b}`$ for $`a, b \ge 0`$, which allows us to take perfect squares out of the root: $`\sqrt{72} = \sqrt{36 \cdot 2} = 6\sqrt{2}`$. Be careful with squares: $`\sqrt{x^2} = |x|`$, not $`x`$, because the root is never negative; $`\sqrt{(-3)^2} = 3`$. By convention we do not leave a root in the denominator; the process of removing it is called **rationalizing**. For a single root multiply the top and bottom by that root: $`\frac{5}{\sqrt{5}} = \sqrt{5}`$. For a sum with a root use the difference of squares:
``` math
\frac{4}{\sqrt{5} - 1} = \frac{4(\sqrt{5} + 1)}{(\sqrt{5} - 1)(\sqrt{5} + 1)} = \frac{4(\sqrt{5} + 1)}{5 - 1} = \sqrt{5} + 1.
```

### Rational expressions

A **rational expression** is a fraction whose numerator and denominator are polynomials. All the rules for numerical fractions of Chapter 3 apply, with one new concern: the denominator must not be zero, so every simplification carries a **domain restriction**.

##### Simplifying.

Factor the numerator and the denominator, then cancel *common factors*:
``` math
\frac{x^2 - 9}{x^2 - x - 6} = \frac{(x - 3)(x + 3)}{(x - 3)(x + 2)} = \frac{x + 3}{x + 2}, \qquad x \neq 3,\ x \neq -2.
```
The restriction $`x \neq 3`$ must be remembered: the original expression is undefined at $`x = 3`$, even though the simplified one is not. Strictly speaking, the two expressions are equal wherever both are defined.

##### Multiplying and dividing.

Multiply numerators and denominators (after factoring, cancel first), and divide by multiplying by the reciprocal:
``` math
\frac{x}{x^2 - 4} \cdot \frac{x + 2}{x^2} = \frac{x}{(x - 2)(x + 2)} \cdot \frac{x + 2}{x^2} = \frac{1}{x(x - 2)}.
```

##### Adding and subtracting.

Use a common denominator, as for numbers:
``` math
\frac{1}{x} + \frac{2}{x + 3} = \frac{(x + 3) + 2x}{x(x + 3)} = \frac{3x + 3}{x(x + 3)} = \frac{3(x + 1)}{x(x + 3)}.
```
``` math
\frac{x}{x - 1} - \frac{1}{x + 1} = \frac{x(x + 1) - (x - 1)}{(x - 1)(x + 1)} = \frac{x^2 + 1}{x^2 - 1}.
```

> **Common Pitfall: Cancel factors, not terms**
>
> Only a *factor* common to the whole numerator and the whole denominator can be canceled. In $`\frac{x + 3}{3}`$ the $`3`$ in the numerator is a term, and the fraction does not simplify to $`x`$ (at $`x = 6`$ it is $`3`$, not $`6`$). Likewise $`\frac{x^2 + 1}{x^2 - 1}`$ above is already in simplest form. If you cannot factor an expression into a product, you cannot cancel it.

## Solving Equations

The balance principle of Chapter 5, doing the same thing to both sides, remains the foundation. The new difficulty is that some operations are **not reversible**, and using them can add solutions that do not exist or remove solutions that do.

### Safe and unsafe operations

<div id="tab:safesteps">

| **Operation on both sides** | **Effect on the solution set** |
|:---|:---|
| Add or subtract the same quantity | safe (reversible) |
| Multiply or divide by a nonzero *constant* | safe |
| Multiply by an expression containing $`x`$ (for example to clear denominators) | may add *extraneous* solutions: check them |
| Square both sides | may add extraneous solutions ($`(-1)^2 = 1^2`$): check them |
| Divide by an expression containing $`x`$ | may *lose* solutions (those where it is zero) |

Which steps are safe when solving equations.

</div>

The rule that follows is simple and absolute: **whenever you use an unsafe step, substitute each candidate into the original equation.**

### Rational equations

To solve an equation with fractions, multiply both sides by the common denominator, which is an unsafe step.

> **Example: Two valid solutions**
>
> Solve $`\frac{1}{x} + \frac{1}{x + 1} = \frac{5}{6}`$. Multiply by $`6x(x + 1)`$: $`6(x + 1) + 6x = 5x(x + 1)`$, so $`12x + 6 = 5x^2 + 5x`$, that is $`5x^2 - 7x - 6 = 0`$. The discriminant is $`49 + 120 = 169`$, so $`x = \frac{7 \pm 13}{10} = 2`$ or $`-\frac{3}{5}`$. Check: for $`x = 2`$, $`\frac{1}{2} + \frac{1}{3} = \frac{5}{6}`$, and for $`x = -0.6`$, $`-\frac{5}{3} + \frac{5}{2} = \frac{5}{6}`$. Both are valid.

> **Example: An extraneous solution**
>
> Solve $`\frac{x}{x - 2} = \frac{2}{x - 2} + 3`$. Multiply by $`x - 2`$: $`x = 2 + 3(x - 2)`$, so $`x = 3x - 4`$ and $`x = 2`$. But $`x = 2`$ makes the denominators zero, so it is not allowed. The equation has **no solution**. The candidate $`x = 2`$ is *extraneous*: it solves the cleared equation but not the original one.

### Radical equations

To remove a square root we isolate it and square both sides.

> **Example: Squaring creates a false solution**
>
> Solve $`\sqrt{x + 2} = x`$. Squaring gives $`x + 2 = x^2`$, so $`x^2 - x - 2 = 0`$ and $`(x - 2)(x + 1) = 0`$, with candidates $`x = 2`$ and $`x = -1`$. Check: $`\sqrt{4} = 2`$ works, but for $`x = -1`$ we get $`\sqrt{1} = 1 \neq -1`$. The only solution is $`x = 2`$.

### Equations in quadratic form

Some equations are quadratic in disguise. For $`x^4 - 5x^2 + 4 = 0`$ let $`u = x^2`$. The equation becomes $`u^2 - 5u + 4 = 0`$, so $`(u - 1)(u - 4) = 0`$ and $`u = 1`$ or $`u = 4`$. Returning to $`x`$: $`x^2 = 1`$ gives $`x = \pm 1`$ and $`x^2 = 4`$ gives $`x = \pm 2`$. There are four solutions. Substitution turns a hard problem into one we already know how to solve.

> **Common Pitfall: Dividing by a variable**
>
> From $`x^2 = 3x`$ it is tempting to divide both sides by $`x`$ and conclude $`x = 3`$. But $`x = 0`$ is also a solution, and it was lost. Instead, move everything to one side and factor: $`x^2 - 3x = x(x - 3) = 0`$, which gives $`x = 0`$ or $`x = 3`$.

## Factoring

Factoring is expanding in reverse, and it is often the key step: a product is zero exactly when one of its factors is zero, and a common factor can be canceled. The skill is to recognize patterns. A reliable strategy is to try the following in order.

1.  **Take out the greatest common factor** (GCF): $`6x^3 + 9x^2 = 3x^2(2x + 3)`$.

2.  **Look for a special form.** Difference of squares: $`a^2 - b^2 = (a - b)(a + b)`$, so $`x^2 - 9 = (x - 3)(x + 3)`$ and $`4x^2 - 25 = (2x - 5)(2x + 5)`$. Perfect-square trinomials: $`a^2 \pm 2ab + b^2 = (a \pm b)^2`$, so $`x^2 + 6x + 9 = (x + 3)^2`$. Sum and difference of cubes: $`a^3 + b^3 = (a + b)(a^2 - ab + b^2)`$ and $`a^3 - b^3 = (a - b)(a^2 + ab + b^2)`$, so $`x^3 - 8 = (x - 2)(x^2 + 2x + 4)`$ and $`x^3 + 27 = (x + 3)(x^2 - 3x + 9)`$.

3.  **Factor a trinomial.** For $`x^2 + bx + c`$ find two numbers with sum $`b`$ and product $`c`$: $`x^2 + 5x + 6 = (x + 2)(x + 3)`$. For $`ax^2 + bx + c`$ with $`a \neq 1`$ use the *ac method*: find two numbers with product $`ac`$ and sum $`b`$, split the middle term, and group. For $`6x^2 + 7x - 3`$, $`ac = -18`$ and the numbers $`9`$ and $`-2`$ have sum $`7`$, so
    ``` math
    6x^2 + 9x - 2x - 3 = 3x(2x + 3) - (2x + 3) = (2x + 3)(3x - 1).
    ```

4.  **Try grouping** for four terms: $`x^3 + 2x^2 + 3x + 6 = x^2(x + 2) + 3(x + 2) = (x + 2)(x^2 + 3)`$.

5.  **Check by expanding**, and stop when no factor can be broken further. Over the real numbers the sum of squares $`x^2 + 4`$ does not factor.

> **Example: Factoring to solve and to simplify**
>
> To solve $`2x^2 = 5x + 3`$, write $`2x^2 - 5x - 3 = (2x + 1)(x - 3) = 0`$, so $`x = -\frac{1}{2}`$ or $`x = 3`$. To simplify $`\frac{x^2 + 7x + 12}{x^2 - 16}`$, factor: $`\frac{(x + 3)(x + 4)}{(x - 4)(x + 4)} = \frac{x + 3}{x - 4}`$ for $`x \neq -4, 4`$.

> **AI Connection: Factored forms in probability**
>
> Factoring appears constantly in probability and statistics. The variance of a yes/no variable with success probability $`p`$ is $`p - p^2 = p(1 - p)`$, which is immediately seen to be largest at $`p = \frac{1}{2}`$, where it equals $`\frac{1}{4}`$, and zero at $`p = 0`$ and $`p = 1`$. A difference of squares shows that $`1 - \sigma(x)^2 = (1 - \sigma(x))(1 + \sigma(x))`$, and the factored form is the one that reveals the behavior of the sigmoid for large inputs. In general, a factored form shows the zeros of an expression at a glance.

## Working with Inequalities

### Notation and rules

An **inequality** compares two expressions with $`<`$, $`\le`$, $`>`$, or $`\ge`$. Its solutions form a set of numbers, usually an interval, written in **interval notation**: $`(a, b)`$ excludes the endpoints, $`[a, b]`$ includes them, and $`\infty`$ is never included.

<div id="tab:intervals">

| **Inequality** | **Interval** | **Meaning** |
|:---|:---|:---|
| $`x < -3`$ | $`(-\infty, -3)`$ | all numbers less than $`-3`$ |
| $`-2 < x \le 2`$ | $`(-2, 2]`$ | greater than $`-2`$, at most $`2`$ |
| $`x \ge 1`$ | $`[1, \infty)`$ | $`1`$ and everything above |
| $`x < -2`$ or $`x > 3`$ | $`(-\infty, -2) \cup (3, \infty)`$ | two separate pieces |

Inequalities and interval notation. The symbol $`\cup`$ means “or” (union).

</div>

An inequality is solved like an equation, with one critical exception: **multiplying or dividing by a negative number reverses the inequality**. From $`-2x > 6`$ we get $`x < -3`$, because dividing by $`-2`$ flips the sign. (Check: $`x = -4`$ gives $`-2 \cdot (-4) = 8 > 6`$, correct.) Adding or subtracting a number, or multiplying by a positive number, keeps the direction.

> **Example: Linear and compound inequalities**
>
> \(a\) $`5x - 4 \le 16`$: add $`4`$, divide by $`5`$: $`x \le 4`$, that is $`(-\infty, 4]`$.\
> (b) $`-1 < 2x + 3 \le 7`$: do the same operation on all three parts: $`-4 < 2x \le 4`$, so $`-2 < x \le 2`$, that is $`(-2, 2]`$.

Figure <a href="#fig:numberline7" data-reference-type="ref" data-reference="fig:numberline7">7.2</a> shows solution sets on the number line, with an open circle for an excluded endpoint and a filled circle for an included one.

<figure id="fig:numberline7" data-latex-placement="H">
<p>*[Figure omitted in the Markdown version; see the PDF.]*</p>
<figcaption>Solution sets on the number line. Open circles exclude an endpoint, filled circles include it.</figcaption>
</figure>

### Quadratic and rational inequalities

To solve $`x^2 - x - 6 > 0`$, factor: $`(x - 3)(x + 2) > 0`$. The product can change sign only at its zeros $`x = -2`$ and $`x = 3`$, which divide the line into three intervals. Test one point in each, in a **sign chart**: at $`x = -3`$ the product is $`(-6)(-1) = 6 > 0`$, at $`x = 0`$ it is $`(-3)(2) = -6 < 0`$, and at $`x = 4`$ it is $`(1)(6) = 6 > 0`$. The inequality holds on $`(-\infty, -2) \cup (3, \infty)`$, exactly where the parabola lies above the $`x`$-axis (Figure <a href="#fig:signchart" data-reference-type="ref" data-reference="fig:signchart">7.3</a>). For $`x^2 - 5x + 6 \le 0`$ the same method gives $`[2, 3]`$, where the parabola is below the axis, and the endpoints are included because of $`\le`$.

<figure id="fig:signchart" data-latex-placement="H">
<p>*[Figure omitted in the Markdown version; see the PDF.]*</p>
<figcaption>The solution of <span class="math inline"><em>x</em><sup>2</sup> − <em>x</em> − 6 &gt; 0</span> (red) is where the parabola <span class="math inline"><em>y</em> = <em>x</em><sup>2</sup> − <em>x</em> − 6</span> is above the <span class="math inline"><em>x</em></span>-axis.</figcaption>
</figure>

**Rational inequalities** use the same idea, with critical points at the zeros of the numerator and the denominator. For $`\frac{x - 1}{x + 2} \ge 0`$ the critical points are $`x = 1`$ (the fraction is zero, allowed) and $`x = -2`$ (undefined, never allowed). Testing points gives positive for $`x < -2`$, negative between $`-2`$ and $`1`$, and positive for $`x > 1`$, so the solution is $`(-\infty, -2) \cup [1, \infty)`$.

> **Common Pitfall: Never multiply an inequality by an unknown sign**
>
> To solve $`\frac{x - 1}{x + 2} \ge 0`$ one might multiply by $`x + 2`$. But the sign of $`x + 2`$ depends on $`x`$, so the direction of the inequality would depend on $`x`$ as well. Use a sign chart instead.

### Several inequalities at once: feasible regions

An inequality in two variables describes a region of the plane, and several inequalities describe the region where all of them hold, the **feasible region**. The constraints $`x + y \le 5`$, $`x \ge 0`$, $`y \ge 0`$ give the triangle of Figure <a href="#fig:feasible" data-reference-type="ref" data-reference="fig:feasible">7.4</a>. The corner points are found by solving pairs of boundary equations (the systems of Chapter 5). A linear objective such as $`R = 3x + 2y`$ attains its maximum at a corner: the values at $`(0,0)`$, $`(5,0)`$, $`(0,5)`$ are $`0`$, $`15`$, $`10`$, so the best point is $`(5, 0)`$.

<figure id="fig:feasible" data-latex-placement="H">
<p>*[Figure omitted in the Markdown version; see the PDF.]*</p>
<figcaption>The feasible region of <span class="math inline"><em>x</em> + <em>y</em> ≤ 5</span>, <span class="math inline"><em>x</em> ≥ 0</span>, <span class="math inline"><em>y</em> ≥ 0</span>. The dashed line is the objective <span class="math inline">3<em>x</em> + 2<em>y</em> = 15</span>, which touches the region only at the corner <span class="math inline">(5, 0)</span>.</figcaption>
</figure>

> **AI Connection: Inequalities as decision rules and constraints**
>
> Inequalities are the language of classification and optimization. A linear classifier with score $`z = \mathbf{w}\cdot\mathbf{x} + b`$ predicts the positive class when $`z > 0`$, and for the one-dimensional score $`0.8x - 4`$ this means $`x > 5`$. A support vector machine demands more: it requires every training point to satisfy the **margin constraint** $`y_i(\mathbf{w}\cdot\mathbf{x}_i + b) \ge 1`$, with $`y_i = \pm 1`$. For $`\mathbf{w} = (1, 1)`$ and $`b = -3`$ the point $`(3, 2)`$ with label $`+1`$ has $`y(\mathbf{w}\cdot\mathbf{x} + b) = 2`$ and satisfies the constraint, $`(1, 1)`$ with label $`-1`$ gives exactly $`1`$ and lies on the margin, while $`(2, 1.5)`$ with label $`+1`$ gives $`0.5`$ and violates it. Simple bounds are inequalities too: a probability must satisfy $`0 \le p \le 1`$, and clipping a value $`x`$ to a range, $`\min(\max(x, \ell), u)`$, enforces $`\ell \le x \le u`$. (Inequalities with absolute values are treated in the next chapter.)

## Applications in AI

### Least squares by completing the square

Fit the model $`\hat{y} = wx`$ to data $`(x_i, y_i)`$ by minimizing the squared error $`L(w) = \sum_i (y_i - w x_i)^2`$. Expanding each square gives
``` math
L(w) = \Bigl(\sum x_i^2\Bigr) w^2 - 2\Bigl(\sum x_i y_i\Bigr) w + \sum y_i^2,
```
a quadratic in $`w`$. Completing the square (Chapter 5) writes it as
``` math
L(w) = \Bigl(\sum x_i^2\Bigr)\left(w - \frac{\sum x_i y_i}{\sum x_i^2}\right)^2 + \sum y_i^2 - \frac{\bigl(\sum x_i y_i\bigr)^2}{\sum x_i^2}.
```
The first term is never negative, so the loss is smallest when it vanishes:
``` math
w^{*} = \frac{\sum x_i y_i}{\sum x_i^2}, \qquad L_{\min} = \sum y_i^2 - \frac{\bigl(\sum x_i y_i\bigr)^2}{\sum x_i^2}.
```
This is least-squares regression solved by algebra alone, with no calculus. For the data $`x = (1, 2, 3)`$ and $`y = (2, 4, 5)`$ we get $`\sum xy = 25`$, $`\sum x^2 = 14`$, and $`\sum y^2 = 45`$, so $`w^{*} = \frac{25}{14} \approx 1.786`$ and $`L_{\min} = 45 - \frac{625}{14} = \frac{5}{14} \approx 0.357`$.

### Squared distances by expansion

Nearest-neighbor search, clustering, and kernel methods all need the distances between many pairs of points. The squared distance between two vectors can be expanded like $`(a - b)^2`$:
``` math
\|\mathbf{a} - \mathbf{b}\|^2 = \|\mathbf{a}\|^2 - 2\,\mathbf{a}\cdot\mathbf{b} + \|\mathbf{b}\|^2.
```
For $`\mathbf{a} = (1, 2)`$ and $`\mathbf{b} = (4, 6)`$: $`5 + 52 - 2 \cdot 16 = 25`$, so the distance is $`5`$. The expanded form is much faster for large collections, because $`\|\mathbf{a}\|^2`$ and $`\|\mathbf{b}\|^2`$ are computed once per vector and all the dot products $`\mathbf{a}_i \cdot \mathbf{b}_j`$ form a single matrix product, which libraries execute very efficiently. For vectors of length $`1`$ the formula reduces to $`2 - 2\,\mathbf{a}\cdot\mathbf{b}`$, which is why distance and cosine similarity are interchangeable for normalized embeddings. One caution: rounding can make a tiny squared distance slightly negative, so implementations clip at zero.

### The variance formula and numerical cancellation

The variance is the average squared deviation from the mean $`\mu`$. Expanding the square and using $`\frac{1}{n}\sum x_i = \mu`$,
``` math
\frac{1}{n}\sum (x_i - \mu)^2 = \frac{1}{n}\sum x_i^2 - 2\mu \cdot \frac{1}{n}\sum x_i + \mu^2 = \overline{x^2} - \mu^2,
```
the “mean of squares minus square of the mean”. For the data $`2, 4, 4, 4, 5, 5, 7, 9`$ this is $`29 - 25 = 4`$. The formula is exact on paper, but for data with a large offset it subtracts two huge, nearly equal numbers and loses all its digits (Chapter 1). For the four numbers $`10^9 + 4`$, $`10^9 + 7`$, $`10^9 + 13`$, $`10^9 + 16`$, whose true variance is $`22.5`$, the formula in double precision returns $`-128`$, which is impossible for a variance. Two remedies are the *two-pass* formula (compute the mean, then the average squared deviation) and **Welford’s one-pass algorithm**, which updates the mean and the sum of squared deviations incrementally and never subtracts large numbers. The expansion also shows why shifting the data by a constant does not change the variance, which is the reason that subtracting a typical value before using the formula repairs it.

### Equivalent forms and numerical stability

Algebra gives several equivalent formulas for the same function, and the right one depends on the input. For the sigmoid,
``` math
\sigma(x) = \frac{1}{1 + e^{-x}} = \frac{e^{x}}{1 + e^{x}}, \qquad 1 - \sigma(x) = \sigma(-x).
```
Both forms are equal, but for large negative $`x`$ the first computes $`e^{-x}`$ and overflows, while the second is safe; for large positive $`x`$ the opposite is true. Libraries choose the form according to the sign of $`x`$. For the logarithm of the sigmoid, which appears in the cross-entropy loss, $`\log\sigma(x) = -\log(1 + e^{-x})`$, and the function $`\text{softplus}(z) = \log(1 + e^{z})`$ can be rewritten for $`z > 0`$ as
``` math
\log(1 + e^{z}) = \log\bigl(e^{z}(e^{-z} + 1)\bigr) = z + \log(1 + e^{-z}),
```
so that the exponential never has a large argument. In code, $`\text{softplus}(z) = \max(z, 0) + \log\bigl(1 + e^{-|z|}\bigr)`$ is safe for every $`z`$. The same trick gives the stable $`\log\sum e^{x_i} = m + \log\sum e^{x_i - m}`$ with $`m = \max_i x_i`$ (Chapter 2). With these forms $`\log\sigma(-1000) = -1000`$ is computed correctly, whereas the naive formula overflows.

## Code Lab: Algebraic Manipulation in Python

This lab turns the chapter into running code. You need Python 3.10 or newer, NumPy, and SymPy. The complete scripts (`lab1_expand_factor.py` to `lab4_algebra_in_ai.py`) and a Jupyter notebook are in the companion repository, in the folder `ch07_algebraic_manipulations/`. Predict each output before you run the code.

### Lab 1: Expanding, factoring, and testing identities

    import sympy as sp

    x, a, b = sp.symbols("x a b")
    print(sp.expand((a + b) ** 2))          # a**2 + 2*a*b + b**2
    print(sp.expand((x + 2) ** 3))          # x**3 + 6*x**2 + 12*x + 8
    print(sp.factor(6 * x ** 2 + 7 * x - 3))          # (2*x + 3)*(3*x - 1)
    print(sp.factor(x ** 3 + 2 * x ** 2 + 3 * x + 6)) # (x + 2)*(x**2 + 3)
    print(sp.factor(x ** 3 - 8))            # (x - 2)*(x**2 + 2*x + 4)
    print(sp.factor(x ** 2 + 4))            # x**2 + 4   (no real factors)

SymPy proves identities symbolically. A quick numerical test gives evidence, and it can *disprove* a claimed identity with a single counterexample. The function below skips the points where either side is undefined.

    import math
    import random

    def is_identity(f, g, trials=200, lo=-10.0, hi=10.0, tol=1e-9, seed=0):
        rng, tested = random.Random(seed), 0
        for _ in range(trials):
            x = rng.uniform(lo, hi)
            try:
                u, v = f(x), g(x)
            except (ZeroDivisionError, ValueError, OverflowError):
                continue                          # outside the common domain
            tested += 1
            if abs(u - v) > tol * max(1.0, abs(u), abs(v)):
                return False
        return tested > 0

    print(is_identity(lambda t: (t + 3) * (t - 5), lambda t: t**2 - 2*t - 15))  # True
    print(is_identity(lambda t: (t + 3) * (t - 5), lambda t: t**2 - 15))        # False
    print(is_identity(lambda t: (t**2 - 9) / (t - 3), lambda t: t + 3))         # True
    print(is_identity(lambda t: math.sqrt(t * t), lambda t: t))                 # False
    print(is_identity(lambda t: math.sqrt(t * t), abs))                         # True

### Lab 2: Rational expressions and extraneous solutions

    print(sp.cancel((x**2 - 9) / (x**2 - x - 6)))     # (x + 3)/(x + 2)
    print(sp.together(1 / x + 1 / (x + 1)))           # (2*x + 1)/(x*(x + 1))
    print(sp.radsimp(6 / (3 + sp.sqrt(3))))           # 3 - sqrt(3)
    print(sp.sqrt(50))                                # 5*sqrt(2)

The function `valid_solutions` implements the rule of the chapter: substitute each candidate into the *original* equation.

    def valid_solutions(residual, candidates, tol=1e-9):
        good = []
        for c in candidates:
            try:
                if abs(residual(c)) < tol:
                    good.append(c)
            except (ZeroDivisionError, ValueError):
                pass                              # cannot even be evaluated
        return good

    # x/(x-2) = 2/(x-2) + 3: clearing denominators leaves the candidate x = 2
    res = lambda t: t / (t - 2) - (2 / (t - 2) + 3)
    print(valid_solutions(res, [2.0]))                          # []   no solution

    # sqrt(x+2) = x: squaring leaves the candidates -1 and 2
    res = lambda t: math.sqrt(t + 2) - t
    print(valid_solutions(res, [-1.0, 2.0]))                    # [2.0]

    # 1/x + 1/(x+1) = 5/6: both candidates are valid
    res = lambda t: 1 / t + 1 / (t + 1) - 5 / 6
    print(valid_solutions(res, [-0.6, 2.0]))                    # [-0.6, 2.0]

    print(sorted(sp.solve(x**4 - 5*x**2 + 4, x)))    # [-2, -1, 1, 2]

### Lab 3: Inequalities

A solver for $`ax + b \;\text{op}\; c`$ must flip the operator when $`a < 0`$ and handle the case $`a = 0`$:

    import math

    def solve_linear_inequality(a, b, c, op):
        rhs = c - b
        if a == 0:
            holds = {"<": 0 < rhs, "<=": 0 <= rhs, ">": 0 > rhs, ">=": 0 >= rhs}[op]
            return "all real numbers" if holds else "no solution"
        bound = rhs / a
        if a < 0:                                  # dividing by a negative flips it
            op = {"<": ">", "<=": ">=", ">": "<", ">=": "<="}[op]
        closed = "=" in op
        if op.startswith("<"):
            return (-math.inf, bound, False, closed)
        return (bound, math.inf, closed, False)

    print(solve_linear_inequality(5, -4, 16, "<="))   # (-inf, 4.0, False, True)
    print(solve_linear_inequality(-2, 0, 6, ">"))     # (-inf, -3.0, False, False)
    print(solve_linear_inequality(0, 9, 5, "<"))      # no solution
    print(solve_linear_inequality(0.8, -4, 0, ">"))   # (5.0, inf, False, False)

SymPy solves quadratic and rational inequalities, and a test point in each interval reproduces the sign chart:

    solve = lambda rel: sp.solve_univariate_inequality(rel, x, relational=False)
    print(solve(x**2 - x - 6 > 0))       # Union(Interval.open(-oo, -2), Interval.open(3, oo))
    print(solve(x**2 - 5*x + 6 <= 0))    # Interval(2, 3)
    print(solve((x - 1) / (x + 2) >= 0)) # Union(Interval.open(-oo, -2), Interval(1, oo))

    f = lambda t: t**2 - t - 6
    for t in (-3, 0.5, 4):               # one test point per interval
        print(t, f(t))                   # -3: 6.0   0.5: -6.25   4: 6.0

A feasible region can be explored by random sampling. Here we estimate the area of the triangle $`x + y \le 5`$, $`x, y \ge 0`$ (exact value $`12.5`$) and check the margin constraints from the chapter:

    import numpy as np

    rng = np.random.default_rng(0)
    pts = rng.uniform(0, 6, size=(100_000, 2))
    print((pts[:, 0] + pts[:, 1] <= 5).mean() * 36)      # about 12.5

    w, b = np.array([1.0, 1.0]), -3.0
    for xi, yi in (((3, 2), +1), ((1, 1), -1), ((2, 1.5), +1)):
        print(xi, yi * (w @ np.array(xi) + b))           # 2.0   1.0   0.5 (violates)

### Lab 4: Algebra that makes AI computations work

    def least_squares_slope(xs, ys):
        xs, ys = np.asarray(xs, float), np.asarray(ys, float)
        return float((xs * ys).sum() / (xs ** 2).sum())    # vertex of the parabola

    print(least_squares_slope([1, 2, 3], [2, 4, 5]))       # 1.7857142857142858 = 25/14
    print(np.linalg.lstsq(np.array([[1.], [2.], [3.]]), [2., 4., 5.], rcond=None)[0])
    # [1.78571429]

    def squared_distances(A, B):
        A, B = np.asarray(A, float), np.asarray(B, float)
        d2 = (A**2).sum(1)[:, None] - 2 * A @ B.T + (B**2).sum(1)[None, :]
        return np.maximum(d2, 0.0)

    rng = np.random.default_rng(0)
    A, B = rng.normal(size=(300, 16)), rng.normal(size=(200, 16))
    direct = ((A[:, None, :] - B[None, :, :]) ** 2).sum(-1)    # slow, memory hungry
    print(np.allclose(squared_distances(A, B), direct))        # True

Now the variance example, where an exact formula fails and an equivalent one does not:

    def variance_naive(xs):
        xs = np.asarray(xs, float)
        return float((xs ** 2).mean() - xs.mean() ** 2)

    def variance_welford(xs):
        n, mean, m2 = 0, 0.0, 0.0
        for v in xs:
            n += 1
            delta = v - mean
            mean += delta / n
            m2 += delta * (v - mean)
        return m2 / n

    small = [2, 4, 4, 4, 5, 5, 7, 9]
    big = [1e9 + v for v in (4, 7, 13, 16)]
    print(variance_naive(small), variance_welford(small))    # 4.0 4.0
    print(variance_naive(big), variance_welford(big))        # -128.0 22.5

Finally, equivalent forms that avoid overflow:

    def softplus(z):
        return max(z, 0.0) + math.log1p(math.exp(-abs(z)))

    log_sigmoid = lambda x: -softplus(-x)

    def logsumexp(xs):
        m = max(xs)
        return m + math.log(sum(math.exp(v - m) for v in xs))

    # math.log(1 / (1 + math.exp(1000)))  raises OverflowError
    print(log_sigmoid(-1000.0))               # -1000.0
    print(round(logsumexp([1000, 1001]), 4))  # 1001.3133

> **AI Connection: What the lab shows**
>
> A manipulation can be valid on paper and still be a bad program. Testing an identity at random points catches slips cheaply, substituting candidates into the original equation removes extraneous solutions, and choosing between equivalent forms of a formula is part of writing numerically reliable code. The same algebra that derives the least-squares solution also produces a fast distance matrix, and the same expansion that proves the variance formula explains why it fails for data with a large offset.

### Lab exercises

1.  **(Basic)** Write `is_identity(f, g)` that tests numerically whether two functions agree at random points, skipping points where either is undefined. Why is `True` not a proof, while `False` is?

2.  **(Applied)** Write `valid_solutions(residual, candidates)` that keeps only the candidates satisfying the original equation. Use it on $`\sqrt{2x + 3} = x`$ and on $`\frac{x}{x - 3} = \frac{3}{x - 3} + 2`$.

3.  **(Applied)** Write `solve_linear_inequality(a, b, c, op)` returning an interval, and test it against brute force on a grid of values for several signs of $`a`$ and all four operators.

4.  **(Applied)** Write `least_squares_slope(xs, ys)` returning the optimal $`w`$ and the minimum loss using the completed square, and compare with `np.linalg.lstsq`.

5.  **(Coding)** Write `squared_distances(A, B)` using the expansion, with no Python loops, and compare it with the direct formula on random data. Time both for $`2000`$ points of dimension $`128`$.

6.  **(Challenge)** Implement Welford’s algorithm. Show that the formula “mean of squares minus square of the mean” fails for $`10^9 + (4, 7, 13, 16)`$, and that subtracting the first data point before applying it repairs the formula. Explain why in terms of the expansion of $`(x - \mu)^2`$.

## Common Mistakes to Avoid

1.  **Forgetting the middle term:** $`(a + b)^2 = a^2 + 2ab + b^2`$, not $`a^2 + b^2`$.

2.  **Canceling terms instead of factors:** $`\frac{x + 3}{3} \neq x`$.

3.  **Forgetting domain restrictions** after simplifying a rational expression.

4.  **Not checking candidate solutions** after clearing denominators or squaring.

5.  **Dividing by an expression that can be zero,** which loses the solutions where it vanishes.

6.  **Writing $`\sqrt{x^2} = x`$.** The correct statement is $`\sqrt{x^2} = |x|`$.

7.  **Not flipping an inequality** when multiplying or dividing by a negative number.

8.  **Multiplying an inequality by an expression of unknown sign;** use a sign chart.

9.  **Including infinity with a bracket:** write $`[1, \infty)`$, never $`[1, \infty]`$.

10. **Using a formula that is exact on paper without checking its numerical behavior,** such as the naive variance formula or $`\log(1 + e^{x})`$ for large $`x`$.

## Summary

Algebraic manipulation replaces an expression by an equivalent one that is easier to use. Products are expanded with the distributive law and the special product formulas, and the square of a sum has a middle term that must not be forgotten. Rational expressions are simplified by factoring and canceling common *factors* (never terms), with their domain restrictions kept in mind. Equation solving is safe when we add, subtract, or multiply by nonzero constants, but multiplying by an expression with $`x`$ or squaring can create extraneous solutions and dividing by an expression with $`x`$ can lose solutions, so candidates must be checked in the original equation. Equations in quadratic form are solved by substitution. Factoring proceeds by common factors, special forms, trinomial patterns, and grouping. Inequalities are solved like equations except that multiplying or dividing by a negative number reverses them, and quadratic and rational inequalities are solved with a sign chart and written in interval notation; systems of inequalities define feasible regions whose corner points decide linear optimization problems.

In AI these moves appear as least squares by completing the square, distance matrices by expanding the square, the variance formula and its numerical failure, equivalent forms of the sigmoid and softplus that avoid overflow, and inequality constraints in classifiers. In each case, algebra says what is true and numerical care decides whether the program is right.

The next chapter introduces coordinate systems and graphs.

### Key terms

equivalent expressions, FOIL, special products, binomial coefficients, Pascal’s triangle; radical, rationalizing, rational expression, domain restriction, common denominator; extraneous solution, quadratic form, substitution; factoring, greatest common factor, difference of squares, perfect-square trinomial, sum and difference of cubes, ac method, grouping; inequality, interval notation, union, compound inequality, sign chart, feasible region, margin constraint; completing the square, least squares, squared distance, variance, Welford’s algorithm, softplus, logsumexp, numerical stability.

## Exercises

1.  Expand $`(2x + 3)(x - 4)`$, $`(x - 5)^2`$, and $`(3a + 2b)(3a - 2b)`$.

2.  Use special products to compute $`103^2`$, $`99 \times 101`$, and $`47 \times 53`$ mentally.

3.  Expand $`(x + 2)^3`$ and $`(2x - 1)^3`$.

4.  Simplify $`(2x^3)(4x^2)`$, $`\frac{6x^4y^2}{3x^2y}`$, and $`(3x^2)^3`$.

5.  Simplify $`\sqrt{72}`$ and $`\frac{5}{\sqrt{5}}`$, and rationalize $`\frac{4}{\sqrt{5} - 1}`$.

6.  Simplify $`\frac{x^2 - 9}{x^2 - x - 6}`$ and state the values of $`x`$ that must be excluded.

7.  Simplify $`\frac{x}{x^2 - 4} \cdot \frac{x + 2}{x^2}`$.

8.  Add $`\frac{1}{x} + \frac{2}{x + 3}`$ and simplify.

9.  Subtract $`\frac{x}{x - 1} - \frac{1}{x + 1}`$.

10. Solve $`\frac{3}{x} + \frac{1}{2} = \frac{5}{4}`$.

11. Solve $`\frac{x}{x - 3} = \frac{3}{x - 3} + 2`$.

12. Solve $`\sqrt{2x + 3} = x`$, checking every candidate.

13. Solve $`x^4 - 10x^2 + 9 = 0`$.

14. A student divides both sides of $`x^2 = 3x`$ by $`x`$ and gets $`x = 3`$. What was lost?

15. Factor $`12x^3 - 18x^2`$, $`x^2 + 7x + 12`$, $`4x^2 - 25`$, and $`x^2 - 10x + 25`$.

16. Factor $`2x^2 + 7x + 3`$ and $`6x^2 - 5x - 4`$.

17. Factor $`x^3 + 3x^2 + 2x + 6`$ by grouping.

18. Factor $`x^3 + 27`$ and $`8x^3 - 1`$.

19. Solve by factoring: $`x^2 - x - 12 = 0`$ and $`2x^2 = 5x + 3`$.

20. Solve and write in interval notation: $`5x - 4 \le 16`$; $`-2x > 6`$; $`-1 < 2x + 3 \le 7`$.

21. Solve $`x^2 - x - 6 > 0`$ and $`x^2 - 5x + 6 \le 0`$.

22. Solve $`\frac{x - 1}{x + 2} \ge 0`$.

23. A logistic score is $`z = 0.8x - 4`$. For which $`x`$ is $`z > 0`$? For which $`x`$ is the probability above $`0.9`$ (that is, $`z > \ln 9`$)?

24. For $`\mathbf{w} = (1, 1)`$ and $`b = -3`$, which of these labeled points satisfy the margin constraint $`y(\mathbf{w}\cdot\mathbf{x} + b) \ge 1`$: $`((4,1), +1)`$, $`((0,1), -1)`$, $`((2,2), +1)`$, $`((3,0), -1)`$?

25. For $`x = (1, 2, 3)`$ and $`y = (2, 4, 5)`$ find the slope $`w^{*}`$ minimizing $`\sum (y_i - w x_i)^2`$ and the minimum loss, exactly.

26. Compute the squared distance between $`\mathbf{a} = (1, 2, 3)`$ and $`\mathbf{b} = (4, 6, 3)`$ using $`\|\mathbf{a}\|^2 - 2\mathbf{a}\cdot\mathbf{b} + \|\mathbf{b}\|^2`$.

27. Compute the variance of $`1, 2, 3, 4`$ with the formula $`\overline{x^2} - \mu^2`$. Why can this formula fail for data like $`10^9 + 1, 10^9 + 2, \dots`$?

28. Show that $`1 - \sigma(x) = \sigma(-x)`$ and that $`\log\sigma(x) = -\log(1 + e^{-x})`$.

29. **Challenge.** Prove that the variance does not change if every data value is shifted by the same constant $`c`$, and use this to explain why subtracting a typical value before applying $`\overline{x^2} - \mu^2`$ repairs it. Apply it to $`10^9 + (4, 7, 13, 16)`$.

### Answers to exercises

1.  $`2x^2 - 5x - 12`$; $`x^2 - 10x + 25`$; $`9a^2 - 4b^2`$.

2.  $`103^2 = 10609`$; $`99 \times 101 = 100^2 - 1 = 9999`$; $`47 \times 53 = 50^2 - 3^2 = 2491`$.

3.  $`(x + 2)^3 = x^3 + 6x^2 + 12x + 8`$; $`(2x - 1)^3 = 8x^3 - 12x^2 + 6x - 1`$.

4.  $`8x^5`$; $`2x^2y`$; $`27x^6`$.

5.  $`\sqrt{72} = 6\sqrt{2}`$; $`\frac{5}{\sqrt{5}} = \sqrt{5}`$; $`\frac{4}{\sqrt{5} - 1} = \frac{4(\sqrt{5} + 1)}{5 - 1} = \sqrt{5} + 1`$.

6.  $`\frac{(x - 3)(x + 3)}{(x - 3)(x + 2)} = \frac{x + 3}{x + 2}`$; exclude $`x = 3`$ and $`x = -2`$ (the original denominator is zero there).

7.  $`\frac{x}{(x - 2)(x + 2)} \cdot \frac{x + 2}{x^2} = \frac{1}{x(x - 2)}`$, for $`x \neq 0, \pm 2`$.

8.  $`\frac{(x + 3) + 2x}{x(x + 3)} = \frac{3x + 3}{x(x + 3)} = \frac{3(x + 1)}{x(x + 3)}`$.

9.  $`\frac{x(x + 1) - (x - 1)}{(x - 1)(x + 1)} = \frac{x^2 + 1}{x^2 - 1}`$.

10. $`\frac{3}{x} = \frac{5}{4} - \frac{1}{2} = \frac{3}{4}`$, so $`x = 4`$. Check: $`\frac{3}{4} + \frac{1}{2} = \frac{5}{4}`$.

11. Multiply by $`x - 3`$: $`x = 3 + 2(x - 3)`$, so $`x = 2x - 3`$ and $`x = 3`$. This makes the denominator zero, so it is extraneous: there is no solution.

12. Squaring: $`2x + 3 = x^2`$, so $`x^2 - 2x - 3 = (x - 3)(x + 1) = 0`$ and the candidates are $`3`$ and $`-1`$. Check: $`\sqrt{9} = 3`$ works; $`\sqrt{1} = 1 \neq -1`$ fails. The solution is $`x = 3`$.

13. Let $`u = x^2`$: $`u^2 - 10u + 9 = (u - 1)(u - 9) = 0`$, so $`u = 1`$ or $`9`$, and $`x = \pm 1`$ or $`\pm 3`$.

14. The solution $`x = 0`$ was lost, because dividing by $`x`$ is not allowed when $`x = 0`$. The correct solution is $`x(x - 3) = 0`$: $`x = 0`$ or $`x = 3`$.

15. $`6x^2(2x - 3)`$; $`(x + 3)(x + 4)`$; $`(2x - 5)(2x + 5)`$; $`(x - 5)^2`$.

16. $`(2x + 1)(x + 3)`$; $`(3x - 4)(2x + 1)`$. (Check: $`6x^2 + 3x - 8x - 4 = 6x^2 - 5x - 4`$.)

17. $`x^2(x + 3) + 2(x + 3) = (x + 3)(x^2 + 2)`$.

18. $`x^3 + 27 = (x + 3)(x^2 - 3x + 9)`$; $`8x^3 - 1 = (2x - 1)(4x^2 + 2x + 1)`$.

19. $`(x - 4)(x + 3) = 0`$: $`x = 4`$ or $`-3`$. $`2x^2 - 5x - 3 = (2x + 1)(x - 3) = 0`$: $`x = -\frac{1}{2}`$ or $`3`$.

20. $`x \le 4`$: $`(-\infty, 4]`$. $`x < -3`$: $`(-\infty, -3)`$. $`-4 < 2x \le 4`$, so $`-2 < x \le 2`$: $`(-2, 2]`$.

21. $`(x - 3)(x + 2) > 0`$: $`(-\infty, -2) \cup (3, \infty)`$. $`(x - 2)(x - 3) \le 0`$: $`[2, 3]`$.

22. Critical points $`-2`$ (excluded) and $`1`$ (included): $`(-\infty, -2) \cup [1, \infty)`$.

23. $`z > 0`$ when $`x > 5`$. Probability above $`0.9`$: $`0.8x - 4 > 2.197`$, so $`x > 7.75`$.

24. $`(4,1)`$: $`4 + 1 - 3 = 2 \ge 1`$, satisfied. $`(0,1)`$: $`-1 \cdot (0 + 1 - 3) = 2`$, satisfied. $`(2,2)`$: $`+1 \cdot (4 - 3) = 1`$, satisfied (on the margin). $`(3,0)`$: $`-1 \cdot (3 - 3) = 0 < 1`$, violated.

25. $`\sum xy = 2 + 8 + 15 = 25`$, $`\sum x^2 = 14`$, $`\sum y^2 = 45`$. $`w^{*} = \frac{25}{14}`$ and $`L_{\min} = 45 - \frac{625}{14} = \frac{5}{14} \approx 0.357`$.

26. $`\|\mathbf{a}\|^2 = 14`$, $`\|\mathbf{b}\|^2 = 61`$, $`\mathbf{a}\cdot\mathbf{b} = 4 + 12 + 9 = 25`$, so $`14 - 50 + 61 = 25`$. (Directly: $`9 + 16 + 0 = 25`$.) The distance is $`5`$.

27. $`\overline{x^2} = \frac{1 + 4 + 9 + 16}{4} = 7.5`$, $`\mu = 2.5`$, so the variance is $`7.5 - 6.25 = 1.25`$. For values near $`10^9`$ the terms $`\overline{x^2}`$ and $`\mu^2`$ are huge and almost equal, and their difference loses all significant digits in floating point (it can even be negative).

28. $`1 - \frac{1}{1 + e^{-x}} = \frac{e^{-x}}{1 + e^{-x}}`$; multiplying the numerator and denominator by $`e^{x}`$ gives $`\frac{1}{e^{x} + 1} = \frac{1}{1 + e^{-(-x)}} = \sigma(-x)`$. Also $`\log\sigma(x) = \log\frac{1}{1 + e^{-x}} = -\log(1 + e^{-x})`$.

29. The mean of the shifted data is $`\mu + c`$, and each deviation $`(x_i + c) - (\mu + c) = x_i - \mu`$ is unchanged, so the variance is unchanged. Subtracting a typical value $`c`$ makes the numbers small, so $`\overline{x^2}`$ and $`\mu^2`$ are small and their difference keeps its digits. For $`10^9 + (4, 7, 13, 16)`$ shift by $`10^9`$: values $`4, 7, 13, 16`$ with $`\mu = 10`$, $`\overline{x^2} = \frac{16 + 49 + 169 + 256}{4} = 122.5`$ and variance $`122.5 - 100 = 22.5`$.

## References

- Stewart, J. (2015). *Precalculus: Mathematics for Calculus*. Cengage Learning.

- Lay, D. C. (2012). *Linear Algebra and Its Applications*. Pearson.

- Rosen, K. H. (2018). *Discrete Mathematics and Its Applications*. McGraw-Hill Education.

- Welford, B. P. (1962). Note on a method for calculating corrected sums of squares and products. *Technometrics*, 4(3), 419–420.

- Goldberg, D. (1991). What every computer scientist should know about floating-point arithmetic. *ACM Computing Surveys*, 23(1), 5–48.

- Cortes, C., and Vapnik, V. (1995). Support-vector networks. *Machine Learning*, 20, 273–297.

- Meurer, A., et al. (2017). SymPy: symbolic computing in Python. *PeerJ Computer Science*, 3, e103.

# Coordinate Systems and Graphs

## Introduction

A **coordinate system** turns geometry into numbers. By choosing a reference point and some directions, every location can be described by a list of numbers, and every geometric question, such as how far apart two points are, whether two lines are parallel, or where a line meets a circle, becomes an algebraic one. This is the idea of René Descartes, and it is the reason why Chapters 5 to 7 can be drawn: an equation is a set of points, and a graph is a picture of it.

In AI, coordinates are everywhere. A data point with $`n`$ measured features is a point in $`n`$-dimensional space, and the distance between two such points measures how similar the data are. A pixel has a position in the image; an object detector reports its answer as the coordinates of a box; a classifier separates classes by a line or a hyperplane; and training data can be blended by drawing a line between two points. This chapter builds the toolkit for the plane, and then shows how it extends to many dimensions.

### Why start here?

Geometry mistakes in AI code are subtle because the program still runs. Why does adding an income column in dollars change which neighbors a model finds? Why is a pixel at row $`100`$ at the *top* of an image while a point at $`y = 100`$ is high up in a plot? Why do the nearest and the farthest neighbor look almost equally far away in a space with a thousand features? Why does $`\tan^{-1}(y/x)`$ give the wrong angle in half of the plane? The answers are in this chapter.

### What you will learn

By the end of this chapter you should be able to:

- place points in the Cartesian plane, and use the distance, midpoint, and interpolation formulas;

- compare the Euclidean, Manhattan, and Chebyshev distances in any number of dimensions;

- write the equation of a line in several forms, test for parallel and perpendicular lines, and compute the distance from a point to a line;

- find the center and radius of a circle from its equation, and find where a line meets a circle;

- compute the area of a polygon from its coordinates;

- convert between Cartesian and polar coordinates, and between image and Cartesian coordinates;

- use these tools in AI: nearest neighbors and feature scaling, decision boundaries, bounding boxes and intersection over union, mixup, and the geometry of high-dimensional spaces, and implement them in Python.

### How to read this chapter

The conventions are as before: blue boxes for definitions, gray for examples, green for AI connections, red for pitfalls. The chapter contains its own **code lab** (Section 8.8), with scripts and a notebook in the companion repository, and ends with exercises with answers.

## The Cartesian Plane

The **Cartesian plane** consists of two perpendicular number lines, the horizontal $`x`$-axis and the vertical $`y`$-axis, crossing at the **origin** $`(0, 0)`$. Every point has an **ordered pair** of coordinates $`(x, y)`$: $`x`$ is the signed horizontal distance from the origin (positive to the right) and $`y`$ the signed vertical distance (positive upward). The point $`(3, 2)`$ is $`3`$ units to the right and $`2`$ units up; $`(-2, -5)`$ is $`2`$ units to the left and $`5`$ units down. The order matters: $`(3, 2)`$ and $`(2, 3)`$ are different points.

The axes divide the plane into four **quadrants**, numbered counterclockwise (Figure <a href="#fig:plane" data-reference-type="ref" data-reference="fig:plane">8.1</a>): Quadrant I has $`x > 0, y > 0`$; Quadrant II has $`x < 0, y > 0`$; Quadrant III has $`x < 0, y < 0`$; and Quadrant IV has $`x > 0, y < 0`$. The point $`(-3, 4)`$ is in Quadrant II and $`(2, -1)`$ in Quadrant IV. Points on an axis belong to no quadrant.

<figure id="fig:plane" data-latex-placement="H">
<p>*[Figure omitted in the Markdown version; see the PDF.]*</p>
<figcaption>The Cartesian plane with its four quadrants and four points.</figcaption>
</figure>

### Three dimensions and many dimensions

Adding a third axis gives $`\mathbb{R}^3`$, with points $`(x, y, z)`$. There is no need to stop: a data point with $`n`$ features $`(x_1, x_2, \dots, x_n)`$ is a point of $`\mathbb{R}^n`$, the feature space of Chapter 1. We cannot draw it, but the algebra of the plane carries over, and this is how the geometry of the plane becomes the geometry of data. A $`28 \times 28`$ image from the MNIST dataset of handwritten digits, for instance, has $`784`$ pixel values and is a point in $`\mathbb{R}^{784}`$.

### Two conventions for “up”

In mathematics $`y`$ increases *upward*. In images the convention is different: a pixel is addressed by its **row** and **column**, the origin is in the *top-left* corner, and the row number increases *downward* (Figure <a href="#fig:imagecoords" data-reference-type="ref" data-reference="fig:imagecoords">8.2</a>). An image of height $`H`$ therefore relates to Cartesian coordinates by
``` math
x = \text{col}, \qquad y = (H - 1) - \text{row}.
```
For an image with $`480`$ rows, the pixel at row $`100`$, column $`30`$ is at $`(x, y) = (30, 379)`$, in the upper part of the picture. Mixing up the two conventions flips pictures upside down and swaps $`x`$ and $`y`$, a classic bug in computer vision code.

<figure id="fig:imagecoords" data-latex-placement="H">
<p>*[Figure omitted in the Markdown version; see the PDF.]*</p>
<figcaption>Image coordinates: the origin is at the top-left and rows increase downward. The highlighted pixel is at (row <span class="math inline">1</span>, column <span class="math inline">2</span>).</figcaption>
</figure>

## Plotting Points and Distance

### The distance formula

The distance between $`P = (x_1, y_1)`$ and $`Q = (x_2, y_2)`$ follows from the Pythagorean theorem. Draw a right triangle with $`PQ`$ as the hypotenuse; its horizontal leg has length $`|x_2 - x_1|`$ and its vertical leg $`|y_2 - y_1|`$ (Figure <a href="#fig:distance" data-reference-type="ref" data-reference="fig:distance">8.3</a>), so
``` math
d(P, Q) = \sqrt{(x_2 - x_1)^2 + (y_2 - y_1)^2}.
```
For $`P = (1, 2)`$ and $`Q = (4, 6)`$: $`d = \sqrt{3^2 + 4^2} = \sqrt{25} = 5`$. In three dimensions a third squared difference is added, and in $`\mathbb{R}^n`$ the same pattern gives the **Euclidean distance**
``` math
d(\mathbf{p}, \mathbf{q}) = \sqrt{\sum_{i=1}^{n} (p_i - q_i)^2}.
```
The squares remove the signs, so the order of the points does not matter, and it is the formula behind most nearest-neighbor methods.

<figure id="fig:distance" data-latex-placement="H">
<p>*[Figure omitted in the Markdown version; see the PDF.]*</p>
<figcaption>The distance between <span class="math inline"><em>P</em></span> and <span class="math inline"><em>Q</em></span> is the hypotenuse of a right triangle with legs <span class="math inline">3</span> and <span class="math inline">4</span>.</figcaption>
</figure>

### Other distances

Euclidean distance measures the straight-line, “as the crow flies” distance, but other definitions are useful. For points $`\mathbf{p}`$ and $`\mathbf{q}`$:

- the **Manhattan** (or $`L_1`$) distance $`\sum_i |p_i - q_i|`$ adds the coordinate differences, like walking along the streets of a city grid;

- the **Chebyshev** (or $`L_\infty`$) distance $`\max_i |p_i - q_i|`$ is the largest single difference, the number of moves a king needs on a chessboard;

- the **Minkowski** distance of order $`p`$, $`\bigl(\sum_i |p_i - q_i|^{p}\bigr)^{1/p}`$, contains all of them: $`p = 1`$, $`p = 2`$, and the limit $`p \to \infty`$.

For $`(1, 2)`$ and $`(4, 6)`$ the three values are $`7`$, $`5`$, and $`4`$. They always satisfy $`L_\infty \le L_2 \le L_1`$. The sets of points at distance $`1`$ from the origin have different shapes (Figure <a href="#fig:unitballs" data-reference-type="ref" data-reference="fig:unitballs">8.4</a>): a diamond for $`L_1`$, a circle for $`L_2`$, and a square for $`L_\infty`$. Every one of these is a legitimate **distance**: it is zero only for identical points, it is symmetric, and it obeys the **triangle inequality** $`d(\mathbf{a}, \mathbf{c}) \le d(\mathbf{a}, \mathbf{b}) + d(\mathbf{b}, \mathbf{c})`$, which says that a detour is never shorter than the direct route.

<figure id="fig:unitballs" data-latex-placement="H">
<p>*[Figure omitted in the Markdown version; see the PDF.]*</p>
<figcaption>All points at distance <span class="math inline">1</span> from the origin for the three distances.</figcaption>
</figure>

### Midpoint and interpolation

The **midpoint** of $`P`$ and $`Q`$ is the average of the coordinates, $`M = \left(\frac{x_1 + x_2}{2}, \frac{y_1 + y_2}{2}\right)`$. For $`(2, 4)`$ and $`(6, 8)`$ it is $`(4, 6)`$. More generally, the point a fraction $`t`$ of the way from $`P`$ to $`Q`$ is the **linear interpolation**
``` math
(1 - t)\,P + t\,Q, \qquad 0 \le t \le 1.
```
At $`t = 0`$ it is $`P`$, at $`t = 1`$ it is $`Q`$, and at $`t = \frac{1}{2}`$ it is the midpoint; $`t = \frac{1}{4}`$ gives $`(3, 5)`$ for the points above. A point that divides the segment in the ratio $`m : n`$ (Chapter 4) is the interpolation with $`t = \frac{m}{m + n}`$: the point dividing $`(2, 4)`$ to $`(6, 8)`$ in the ratio $`3 : 1`$ is $`(5, 7)`$.

> **AI Connection: Mixup: interpolating training examples**
>
> **Mixup** is a data-augmentation technique that creates new training examples by interpolating *both* the inputs and the labels of two examples: $`\tilde{\mathbf{x}} = \lambda\mathbf{x}_1 + (1 - \lambda)\mathbf{x}_2`$ and $`\tilde{\mathbf{y}} = \lambda\mathbf{y}_1 + (1 - \lambda)\mathbf{y}_2`$ (Zhang et al., 2018). With $`\lambda = 0.7`$, the inputs $`(1, 2)`$ and $`(5, 0)`$ with one-hot labels $`(1, 0)`$ and $`(0, 1)`$ give the new example $`(2.2, 1.4)`$ with the soft label $`(0.7, 0.3)`$. Geometrically the new point lies on the segment between the two originals, and its label is the matching mixture, which encourages a model to behave linearly between training points.

## Graphs of Equations

The **graph** of an equation in $`x`$ and $`y`$ is the set of all points whose coordinates satisfy it. Chapter 6 graphed equations of the form $`y = f(x)`$; here we also meet equations, such as that of the circle, that are not functions. A straightforward way to graph an equation is to compute points: for $`y = 2x + 1`$, the values $`x = -1, 0, 1, 2`$ give the points $`(-1, -1)`$, $`(0, 1)`$, $`(1, 3)`$, $`(2, 5)`$, which lie on a line. For $`y = x^2`$ the values $`x = -2, -1, 0, 1, 2`$ give the points $`(-2, 4)`$, $`(-1, 1)`$, $`(0, 0)`$, $`(1, 1)`$, $`(2, 4)`$, which lie on a parabola that is symmetric about the $`y`$-axis.

### Circles

A **circle** is the set of points at a fixed distance $`r`$ (the radius) from a center $`(h, k)`$. By the distance formula, a point $`(x, y)`$ is on it exactly when $`\sqrt{(x - h)^2 + (y - k)^2} = r`$, that is
``` math
(x - h)^2 + (y - k)^2 = r^2.
```
The circle with center at the origin and radius $`r`$ is $`x^2 + y^2 = r^2`$. Because this equation gives two values of $`y`$ for most $`x`$, a circle fails the vertical line test of Chapter 6: it is a relation, not a function.

An equation may arrive in the expanded form $`x^2 + y^2 + Dx + Ey + F = 0`$. To see the center and radius we **complete the square** in both variables, a manipulation of Chapter 7.

> **Example: Center and radius from the general form**
>
> Find the circle $`x^2 + y^2 - 4x + 6y - 12 = 0`$. Group and complete the squares: $`(x^2 - 4x + 4) + (y^2 + 6y + 9) = 12 + 4 + 9`$, that is
> ``` math
> (x - 2)^2 + (y + 3)^2 = 25.
> ```
> The center is $`(2, -3)`$ and the radius is $`5`$. Check: the point $`(5, 1)`$ gives $`3^2 + 4^2 = 25`$, so it lies on the circle. If the right side had been $`0`$ or negative, there would be a single point or no real points at all.

A point is *inside* the circle $`x^2 + y^2 = 25`$ if $`x^2 + y^2 < 25`$ and *outside* if $`x^2 + y^2 > 25`$. For example, $`(3, 3)`$ is inside (since $`18 < 25`$), $`(4, 3)`$ is on the circle, and $`(4, 4)`$ is outside ($`32 > 25`$). In this way an inequality describes a region of the plane, as in Chapter 7.

> **Example: Where a line meets a circle**
>
> Find the intersections of $`x^2 + y^2 = 25`$ and $`y = x + 1`$. Substituting, $`x^2 + (x + 1)^2 = 25`$, so $`2x^2 + 2x - 24 = 0`$ and $`x^2 + x - 12 = (x - 3)(x + 4) = 0`$. Then $`x = 3`$ gives $`y = 4`$ and $`x = -4`$ gives $`y = -3`$. The line meets the circle at $`(3, 4)`$ and $`(-4, -3)`$ (Figure <a href="#fig:circleline" data-reference-type="ref" data-reference="fig:circleline">8.5</a>). If the resulting quadratic had a negative discriminant the line would miss the circle; if the discriminant were zero, the line would be *tangent* (touch it at one point).

<figure id="fig:circleline" data-latex-placement="H">
<p>*[Figure omitted in the Markdown version; see the PDF.]*</p>
<figcaption>A line meeting a circle in two points.</figcaption>
</figure>

### Ellipses

Stretching a circle horizontally and vertically gives an **ellipse**, $`\frac{x^2}{a^2} + \frac{y^2}{b^2} = 1`$, with semi-axes $`a`$ and $`b`$. It is the circle transformed by the scalings of Chapter 6. Ellipses appear in AI as the contour lines of Gaussian distributions: the points of equal density of a two-feature Gaussian form an ellipse, which is a circle only if the features have equal spread and are uncorrelated.

## Coordinate Geometry

**Coordinate geometry** (analytic geometry) solves geometric problems with algebra. Its basic object is the line.

### Slope and the equations of a line

The **slope** of the line through $`(x_1, y_1)`$ and $`(x_2, y_2)`$ is $`m = \frac{y_2 - y_1}{x_2 - x_1}`$ (it is undefined for a vertical line, where $`x_1 = x_2`$). For $`(1, 2)`$ and $`(4, 6)`$, $`m = \frac{4}{3}`$. A line has several standard equations, and each is convenient for a different purpose:

- **Slope-intercept form** $`y = mx + b`$: shows the slope and the $`y`$-intercept.

- **Point-slope form** $`y - y_1 = m(x - x_1)`$: use it when you know a point and the slope. For $`(3, 4)`$ and $`m = 2`$: $`y - 4 = 2(x - 3)`$, so $`y = 2x - 2`$.

- **Standard form** $`Ax + By = C`$: works for *every* line including vertical ones ($`B = 0`$). The line through $`(1, 2)`$ and $`(4, 6)`$ is $`4x - 3y = -2`$.

In standard form the vector $`(A, B)`$ is perpendicular to the line, which makes it the natural form for classifiers: the boundary $`w_1 x_1 + w_2 x_2 + b = 0`$ has the weight vector $`(w_1, w_2)`$ perpendicular to it.

### Parallel and perpendicular lines

Two (non-vertical) lines are **parallel** if their slopes are equal, and **perpendicular** if the product of their slopes is $`-1`$, that is, if one slope is the negative reciprocal of the other. A line of slope $`2`$ has the perpendicular slope $`-\frac{1}{2}`$. The exceptions are the horizontal lines (slope $`0`$) and vertical lines (no slope), which are perpendicular to each other. Through $`(3, 4)`$ the line parallel to $`y = 2x - 2`$ is $`y = 2x - 2`$ itself, and the line perpendicular to it is $`y - 4 = -\frac{1}{2}(x - 3)`$, that is $`y = -\frac{x}{2} + 5.5`$.

### Distance from a point to a line

The distance from a point $`(x_0, y_0)`$ to the line $`Ax + By = C`$ is the length of the perpendicular segment:
``` math
d = \frac{|A x_0 + B y_0 - C|}{\sqrt{A^2 + B^2}}.
```
The foot of the perpendicular is $`\left(x_0 - kA,\ y_0 - kB\right)`$ with $`k = \frac{Ax_0 + By_0 - C}{A^2 + B^2}`$: from the point we step back along the direction $`(A, B)`$, which is perpendicular to the line. For the line $`x + 2y = 4`$ and the point $`(3, 2)`$: $`A x_0 + B y_0 - C = 3 + 4 - 4 = 3`$ and $`\sqrt{A^2 + B^2} = \sqrt{5}`$, so
``` math
d = \frac{3}{\sqrt{5}} \approx 1.342, \qquad k = \frac{3}{5}, \qquad \text{foot} = \left(3 - \tfrac{3}{5},\ 2 - \tfrac{6}{5}\right) = (2.4,\ 0.8).
```
Check that the foot is on the line: $`2.4 + 2 \cdot 0.8 = 4`$. Figure <a href="#fig:pointline" data-reference-type="ref" data-reference="fig:pointline">8.6</a> shows the construction.

<figure id="fig:pointline" data-latex-placement="H">
<p>*[Figure omitted in the Markdown version; see the PDF.]*</p>
<figcaption>The distance from <span class="math inline"><em>P</em></span> to a line is the length of the perpendicular from <span class="math inline"><em>P</em></span> to the line.</figcaption>
</figure>

### Intersection of lines

Two lines meet where their equations hold simultaneously, a system of Chapter 5. The lines $`y = 2x + 1`$ and $`y = -x + 4`$ meet at $`(1, 3)`$, and the lines $`2x + y = 7`$ and $`x - y = 2`$ meet at $`(3, 1)`$ (adding the equations gives $`3x = 9`$). Parallel lines have no intersection point, and the determinant $`A_1B_2 - A_2B_1`$ is zero exactly in that case.

### Area of a polygon

The area of a polygon with vertices $`(x_1, y_1), \dots, (x_n, y_n)`$ listed in order around its boundary is given by the **shoelace formula**
``` math
\text{area} = \frac{1}{2}\left|\sum_{i=1}^{n} (x_i y_{i+1} - x_{i+1} y_i)\right|, \qquad (x_{n+1}, y_{n+1}) = (x_1, y_1).
```
For the triangle $`(0,0)`$, $`(4,0)`$, $`(0,3)`$ the terms are $`0`$, $`12`$, $`0`$, giving the area $`6`$. Three points are collinear exactly when this area is $`0`$. Without the absolute value the sum is positive if the vertices run counterclockwise and negative if clockwise, which tells the orientation of the polygon. The formula works for any simple polygon, convex or not: for the L-shaped polygon $`(0,0)`$, $`(4,0)`$, $`(4,1)`$, $`(1,1)`$, $`(1,3)`$, $`(0,3)`$ it gives $`6`$, which is the sum of a $`4 \times 1`$ and a $`1 \times 2`$ rectangle. Image-annotation tools use it to compute the area of a polygon drawn around an object.

## Other Coordinate Systems

### Polar coordinates

A point can also be described by its distance $`r`$ from the origin and the angle $`\theta`$ that the segment from the origin makes with the positive $`x`$-axis, measured counterclockwise (Figure <a href="#fig:polar" data-reference-type="ref" data-reference="fig:polar">8.7</a>). The two descriptions are related by
``` math
x = r\cos\theta, \quad y = r\sin\theta, \qquad r = \sqrt{x^2 + y^2}, \quad \theta = \operatorname{atan2}(y, x).
```
The point $`(3, 4)`$ has $`r = 5`$ and $`\theta = \operatorname{atan2}(4, 3) \approx 0.927`$ radians ($`53.13^{\circ}`$). Conversely, $`r = 2`$ and $`\theta = 60^{\circ}`$ give $`(2\cos 60^{\circ}, 2\sin 60^{\circ}) = (1, \sqrt{3})`$. Polar coordinates are natural for circles and rotations: the circle is simply $`r = 5`$. They are also the language of the complex numbers of Chapter 1: the number $`3 + 4i`$ has modulus $`r = 5`$ and angle $`\theta`$, and Euler’s formula writes it as $`r e^{i\theta}`$.

<figure id="fig:polar" data-latex-placement="H">
<p>*[Figure omitted in the Markdown version; see the PDF.]*</p>
<figcaption>Polar coordinates: the point <span class="math inline">(3, 4)</span> is at distance <span class="math inline"><em>r</em> = 5</span> and angle <span class="math inline"><em>θ</em> ≈ 53.1<sup>∘</sup></span>.</figcaption>
</figure>

> **Common Pitfall: The arctangent gives the wrong quadrant**
>
> The formula $`\theta = \tan^{-1}(y/x)`$ returns angles only between $`-90^{\circ}`$ and $`90^{\circ}`$, so it cannot tell $`(1, 1)`$ from $`(-1, -1)`$: both have $`y/x = 1`$ and give $`45^{\circ}`$, while the true angle of $`(-1, -1)`$ is $`-135^{\circ}`$ (or $`225^{\circ}`$). It also fails for $`x = 0`$. The two-argument function `atan2(y, x)` uses the signs of both coordinates and is correct in every quadrant.

### Normalized coordinates

Coordinates can also be rescaled. An object detector may report a box not in pixels but as fractions of the image size, $`\left(\frac{x}{W}, \frac{y}{H}\right)`$, so that the numbers lie between $`0`$ and $`1`$ and do not depend on the resolution. A box $`(64, 48, 320, 240)`$ in a $`640 \times 480`$ image becomes $`(0.1, 0.1, 0.5, 0.5)`$. This is the ratio idea of Chapter 4 applied to coordinates.

## Applications in AI

### Feature space, nearest neighbors, and scaling

In the **$`k`$-nearest neighbors** method, a new point is classified by the labels of the $`k`$ closest training points, and “closest” means a distance in feature space. The result depends on how the coordinates are scaled. Take a person described by (height in cm, income in dollars), a query $`(170, 50{,}000)`$, and two candidates $`B = (180, 50{,}100)`$ and $`C = (170, 52{,}000)`$. In raw units
``` math
d(\text{query}, B) = \sqrt{10^2 + 100^2} \approx 100.5, \qquad d(\text{query}, C) = \sqrt{0^2 + 2000^2} = 2000,
```
so $`B`$ is nearer: the income, with its huge numbers, dominates the distance, and a $`10`$ cm difference in height hardly matters. If we first standardize the features (Chapter 5), dividing by the typical spreads $`10`$ cm and $`\$10{,}000`$,
``` math
d(\text{query}, B) = \sqrt{1^2 + 0.01^2} \approx 1.00, \qquad d(\text{query}, C) = \sqrt{0^2 + 0.2^2} = 0.2,
```
and now $`C`$ is nearer. The ranking has flipped. Distance-based methods, such as $`k`$-nearest neighbors and $`k`$-means clustering, are only meaningful after the features have been put on comparable scales.

### Decision boundaries and margins

A linear classifier with weights $`\mathbf{w}`$ and bias $`b`$ separates the plane by the line $`\mathbf{w}\cdot\mathbf{x} + b = 0`$, and the class is decided by the *sign* of $`\mathbf{w}\cdot\mathbf{x} + b`$. By the distance formula, the **signed distance** from a point to the boundary is
``` math
\frac{\mathbf{w}\cdot\mathbf{x} + b}{\|\mathbf{w}\|},
```
positive on one side and negative on the other. For $`\mathbf{w} = (1, 2)`$ and $`b = -4`$ (the line $`x_1 + 2x_2 = 4`$), the point $`(3, 2)`$ is at $`+1.342`$, the point $`(0, 0)`$ at $`-1.789`$, and $`(2, 1)`$ is on the line. The farther a point is from the boundary, the more confident the classification is, and a support vector machine chooses the boundary that maximizes the distance to the nearest training points, the **margin**.

Another boundary type comes from distance itself. The points equidistant from two prototypes $`A`$ and $`B`$ form a line, the *perpendicular bisector* of $`AB`$ (see Exercise 28). A classifier that assigns every point to its nearest prototype, as in nearest-neighbor methods and $`k`$-means, therefore divides the plane by pieces of such lines.

### Bounding boxes and intersection over union

Object detectors report an **axis-aligned bounding box** $`(x_{\min}, y_{\min}, x_{\max}, y_{\max})`$. To score a predicted box against the true one, we compute the **intersection over union** (IoU):
``` math
\text{IoU} = \frac{\text{area of the overlap}}{\text{area of the union}} = \frac{\text{area}(A \cap B)}{\text{area}(A) + \text{area}(B) - \text{area}(A \cap B)}.
```
The overlap of two boxes is itself a box, with sides $`\max\bigl(0, \min(x_{\max}^{A}, x_{\max}^{B}) - \max(x_{\min}^{A}, x_{\min}^{B})\bigr)`$ and the analogous expression in $`y`$. For $`A = (0, 0, 4, 4)`$ and $`B = (2, 2, 6, 6)`$ (Figure <a href="#fig:iou" data-reference-type="ref" data-reference="fig:iou">8.8</a>) the overlap is a $`2 \times 2`$ square of area $`4`$, the union has area $`16 + 16 - 4 = 28`$, and $`\text{IoU} = \frac{4}{28} = \frac{1}{7} \approx 0.143`$. An IoU of $`1`$ means a perfect match and $`0`$ means no overlap; detections are commonly counted as correct above a threshold such as $`0.5`$. The coordinates also remind us of the image convention: if boxes come from an image, check whether $`y`$ grows downward.

<figure id="fig:iou" data-latex-placement="H">
<p>*[Figure omitted in the Markdown version; see the PDF.]*</p>
<figcaption>Two boxes overlap in a <span class="math inline">2 × 2</span> square: <span class="math inline">$\text{IoU} = \frac{4}{28} = \frac{1}{7}$</span>.</figcaption>
</figure>

### Geometry in many dimensions

Distances in high-dimensional spaces behave differently from our intuition. Draw $`1000`$ random points in the unit cube $`[0, 1]^d`$ and measure their distances from a random query point. The *relative contrast* $`\frac{d_{\max} - d_{\min}}{d_{\min}}`$ is large in two dimensions and shrinks quickly as $`d`$ grows: in a simulation (Lab 4) it was about $`135`$ for $`d = 2`$, $`3.5`$ for $`d = 10`$, $`0.41`$ for $`d = 100`$, and $`0.12`$ for $`d = 1000`$. In a thousand dimensions the nearest point is hardly nearer than the farthest, so “the nearest neighbor” loses much of its meaning (Beyer et al., 1999; Aggarwal et al., 2001). This is one aspect of the **curse of dimensionality**, and one reason for dimensionality reduction, which finds a few good coordinates for the data. The simplest ingredient of such methods is a **projection**: the coordinate of a point $`\mathbf{x}`$ along a unit direction $`\mathbf{u}`$ is $`\mathbf{x}\cdot\mathbf{u}`$. For the direction $`\mathbf{u} = \frac{1}{\sqrt{2}}(1, 1)`$ the point $`(3, 5)`$ has coordinate $`\frac{8}{\sqrt{2}} \approx 5.66`$.

### Putting it together

<div id="tab:concepts8">

| **Concept** | **Mathematical idea** | **Where it appears in AI** |
|:---|:---|:---|
| Euclidean, $`L_1`$, $`L_\infty`$ | distances in $`\mathbb{R}^n`$ | $`k`$-NN, clustering, regularization |
| Interpolation | $`(1 - t)P + tQ`$ | mixup, blending, animation |
| Line in standard form | $`Ax + By = C`$ | decision boundaries |
| Point-line distance | $`\frac{|\mathbf{w}\cdot\mathbf{x} + b|}{\|\mathbf{w}\|}`$ | margins, confidence |
| Circle and ellipse | $`(x-h)^2 + (y-k)^2 = r^2`$ | contours of Gaussians, balls of radius $`r`$ |
| Shoelace formula | polygon area | annotation tools, geometry checks |
| Polar coordinates | $`(r, \theta)`$, `atan2` | rotations, complex numbers |
| Image coordinates | row down, column right | vision code, box formats |
| Bounding boxes, IoU | overlap over union | detection metrics |
| High-dimensional distance | contrast shrinks with $`d`$ | curse of dimensionality |

Concepts of Chapter 8 and their roles in AI.

</div>

## Code Lab: Coordinates and Geometry in Python

This lab turns the chapter into running code. You need Python 3.10 or newer, NumPy, and Matplotlib. The complete scripts (`lab1_points_distances.py` to `lab4_geometry_in_ai.py`) and a Jupyter notebook are in the companion repository, in the folder `ch08_coordinate_systems/`. Predict each output before you run the code.

### Lab 1: Points and distances

    import math

    def minkowski(p, q, order):
        diffs = [abs(a - b) for a, b in zip(p, q)]
        if order == math.inf:
            return max(diffs)
        return sum(d ** order for d in diffs) ** (1 / order)

    p, q = (1, 2), (4, 6)
    print(minkowski(p, q, 1), minkowski(p, q, 2), minkowski(p, q, math.inf))
    # 7.0 5.0 4
    print(math.dist(p, q), math.dist((1, 2, 3), (4, 6, 3)))        # 5.0 5.0

    def lerp(p, q, t):                  # (1 - t) p + t q
        return tuple((1 - t) * a + t * b for a, b in zip(p, q))

    print(lerp((2, 4), (6, 8), 0.5))    # (4.0, 6.0)   the midpoint
    print(lerp((2, 4), (6, 8), 0.25))   # (3.0, 5.0)
    print(lerp((2, 4), (6, 8), 3 / 4))  # (5.0, 7.0)   divides the segment 3 : 1

The unit balls of the three distances (Figure <a href="#fig:unitballs" data-reference-type="ref" data-reference="fig:unitballs">8.4</a>) can be drawn with Matplotlib; the repository script `lab1_points_distances.py` saves the figure:

    import numpy as np
    import matplotlib.pyplot as plt

    t = np.linspace(0, 2 * np.pi, 400)
    fig, ax = plt.subplots(figsize=(5, 5))
    ax.plot([1, 0, -1, 0, 1], [0, 1, 0, -1, 0], label="L1")
    ax.plot(np.cos(t), np.sin(t), label="L2")
    ax.plot([1, 1, -1, -1, 1], [1, -1, -1, 1, 1], label="L-infinity")
    ax.set_aspect("equal")        # without this the circle is drawn as an ellipse
    ax.legend()
    plt.show()

### Lab 2: Lines, circles, and areas

A line through two points in standard form, with exact arithmetic so that a vertical line is handled correctly:

    from fractions import Fraction

    def line_through(p1, p2):
        (x1, y1), (x2, y2) = [(Fraction(a), Fraction(b)) for a, b in (p1, p2)]
        A, B = y2 - y1, x1 - x2                 # (A, B) is perpendicular to the line
        C = A * x1 + B * y1
        scale = math.lcm(A.denominator, B.denominator, C.denominator)
        A, B, C = int(A * scale), int(B * scale), int(C * scale)
        g = math.gcd(math.gcd(abs(A), abs(B)), abs(C)) or 1
        A, B, C = A // g, B // g, C // g
        return (-A, -B, -C) if A < 0 or (A == 0 and B < 0) else (A, B, C)

    print(line_through((1, 2), (4, 6)))      # (4, -3, -2)     4x - 3y = -2
    print(line_through((3, 4), (4, 6)))      # (2, -1, 2)      y = 2x - 2
    print(line_through((2, 1), (2, 5)))      # (1, 0, 2)       the vertical line x = 2

The distance from a point to a line and the intersection of a line with a circle:

    def point_line_distance(A, B, C, p):
        x0, y0 = p
        value = A * x0 + B * y0 - C
        k = value / (A * A + B * B)
        return abs(value) / math.hypot(A, B), (x0 - k * A, y0 - k * B)

    print(point_line_distance(1, 2, 4, (3, 2)))    # (1.3416..., (2.4, 0.8))

    def line_circle_intersections(m, b, h, k, r):  # y = m x + b with the circle
        A, B = 1 + m * m, 2 * (m * (b - k) - h)
        C = h * h + (b - k) ** 2 - r * r
        disc = B * B - 4 * A * C
        if disc < 0:
            return []
        xs = {(-B + s * math.sqrt(disc)) / (2 * A) for s in (1, -1)}
        return sorted((x, m * x + b) for x in xs)

    print(line_circle_intersections(1, 1, 0, 0, 5))   # [(-4.0, -3.0), (3.0, 4.0)]
    print(line_circle_intersections(0, 9, 0, 0, 5))   # []   the line misses the circle

Circles from the general form by completing the square, and the shoelace area:

    def circle_from_general(D, E, F):        # x^2 + y^2 + Dx + Ey + F = 0
        h, k = -D / 2, -E / 2
        r2 = h * h + k * k - F
        return (h, k, math.sqrt(r2)) if r2 > 0 else None

    print(circle_from_general(-4, 6, -12))   # (2.0, -3.0, 5.0)
    print(circle_from_general(0, 0, 1))      # None: no real circle

    def shoelace_area(points):
        s = 0
        for i, (x1, y1) in enumerate(points):
            x2, y2 = points[(i + 1) 
            s += x1 * y2 - x2 * y1
        return abs(s) / 2

    print(shoelace_area([(0, 0), (4, 0), (0, 3)]))                            # 6.0
    print(shoelace_area([(0, 0), (4, 0), (4, 1), (1, 1), (1, 3), (0, 3)]))    # 6.0

### Lab 3: Polar coordinates, image coordinates, and boxes

    r, theta = math.hypot(3, 4), math.atan2(4, 3)
    print(r, round(theta, 4), round(math.degrees(theta), 2))   # 5.0 0.9273 53.13
    x, y = 2 * math.cos(math.radians(60)), 2 * math.sin(math.radians(60))
    print(round(x, 4), round(y, 4))                            # 1.0 1.7321

    print(round(math.degrees(math.atan2(-1, -1)), 1))   # -135.0   correct
    print(round(math.degrees(math.atan(-1 / -1)), 1))   # 45.0     wrong quadrant

    H = 480
    to_cartesian = lambda row, col: (col, (H - 1) - row)
    print(to_cartesian(100, 30))                        # (30, 379)

Intersection over union for axis-aligned boxes, and normalization of a box:

    def iou(a, b):                       # boxes are (x_min, y_min, x_max, y_max)
        ix = max(0, min(a[2], b[2]) - max(a[0], b[0]))
        iy = max(0, min(a[3], b[3]) - max(a[1], b[1]))
        inter = ix * iy
        area = lambda r: max(0, r[2] - r[0]) * max(0, r[3] - r[1])
        union = area(a) + area(b) - inter
        return inter / union if union else 0.0

    print(iou((0, 0, 4, 4), (2, 2, 6, 6)))        # 0.14285714285714285  = 1/7
    print(iou((0, 0, 4, 4), (0, 0, 4, 4)))        # 1.0
    print(iou((0, 0, 1, 1), (2, 2, 3, 3)))        # 0.0

    x0, y0, x1, y1 = 64, 48, 320, 240             # normalize by the image size 640 x 480
    print((x0 / 640, y0 / 480, x1 / 640, y1 / 480))   # (0.1, 0.1, 0.5, 0.5)

### Lab 4: Geometry in AI

Feature scaling changes who the nearest neighbor is, and a signed distance to the decision boundary measures confidence:

    def nearest(query, points, scale=None):
        q, P = np.asarray(query, float), np.asarray(points, float)
        if scale is not None:
            q, P = q / scale, P / np.asarray(scale, float)
        return int(np.argmin(np.linalg.norm(P - q, axis=1)))

    people = [(180, 50100), (170, 52000)]          # (height in cm, income in $)
    print(nearest((170, 50000), people))                       # 0   raw units
    print(nearest((170, 50000), people, scale=(10, 10000)))    # 1   standardized

    def boundary_distance(w, b, x):
        w = np.asarray(w, float)
        return float((w @ np.asarray(x, float) + b) / np.linalg.norm(w))

    for pt in ((3, 2), (0, 0), (2, 1)):
        print(pt, round(boundary_distance((1, 2), -4, pt), 4))
    # (3, 2) 1.3416    (0, 0) -1.7889    (2, 1) 0.0

Mixup, and the loss of contrast between near and far points as the dimension grows:

    mix = lambda x1, x2, lam: lam * np.asarray(x1, float) + (1 - lam) * np.asarray(x2, float)
    print(mix((1, 2), (5, 0), 0.7), mix((1, 0), (0, 1), 0.7))  # [2.2 1.4] [0.7 0.3]

    def distance_contrast(d, n=1000, seed=0):
        rng = np.random.default_rng(seed)
        X, q = rng.random((n, d)), rng.random(d)
        dist = np.linalg.norm(X - q, axis=1)
        return (dist.max() - dist.min()) / dist.min()

    for d in (2, 10, 100, 1000):
        print(d, round(distance_contrast(d), 3))
    # 2 134.618    10 3.47    100 0.407    1000 0.119

> **AI Connection: What the lab shows**
>
> Every number a model computes about a point depends on the coordinate system it lives in: the scale of each axis decides who the neighbors are, the sign of one linear expression decides the class, the direction of the $`y`$ axis decides whether a box is above or below, and the number of dimensions decides whether “nearest” means anything. A few lines of geometry, and a plot, are the quickest way to check that your data are in the coordinates you think they are.

### Lab exercises

1.  **(Basic)** Write `minkowski(p, q, order)` for points of any dimension, including the order `math.inf`. Check numerically that the triangle inequality holds for random points and the orders $`1`$, $`2`$, and $`\infty`$, and that $`L_\infty \le L_2 \le L_1`$.

2.  **(Applied)** Write `line_through(p1, p2)` returning integers $`(A, B, C)`$ in lowest terms with $`A > 0`$ (or $`A = 0`$ and $`B > 0`$). Make sure that a vertical line, a horizontal line, and a line with fractional coordinates all work, and that the order of the two points does not matter.

3.  **(Applied)** Write `point_line_distance(A, B, C, p)` returning the distance and the foot of the perpendicular. Verify that the foot lies on the line and that the segment from $`p`$ to the foot is perpendicular to the line.

4.  **(Applied)** Write `iou(a, b)` for two boxes. Decide what to return for boxes of zero area, and test boxes that touch along an edge, that are nested, or that do not overlap.

5.  **(Coding)** Write `to_polar(x, y)` and `to_cartesian(r, theta)`. Show that the round trip reproduces the points $`(3,4)`$, $`(-1,-1)`$, $`(0,-3)`$, and $`(-4,0)`$, and explain why `atan(y/x)` fails for the last two.

6.  **(Challenge)** Write `signed_area(points)` using the shoelace formula, so that it is positive for counterclockwise and negative for clockwise polygons. Test it on a rectangle, an L-shape, and the polygon with $`2000`$ vertices on the unit circle, whose area should approach $`\pi`$.

## Common Mistakes to Avoid

1.  **Swapping the coordinates.** $`(3, 2)`$ is not $`(2, 3)`$; in images the order is (row, column), that is $`(y, x)`$.

2.  **Forgetting that image rows grow downward.** The origin of an image is at the top-left.

3.  **Dropping the square root or a square in the distance formula,** or forgetting the square root in the point-line distance.

4.  **Measuring distance on unscaled features.** The feature with the largest numbers dominates.

5.  **Using the slope formula for a vertical line.** The denominator is zero; use the standard form $`Ax + By = C`$.

6.  **Believing that perpendicular lines always have slopes $`-1/m`$.** Horizontal and vertical lines are the exception.

7.  **Using $`\tan^{-1}(y/x)`$ for the polar angle;** use `atan2`.

8.  **Ordering polygon vertices badly.** The shoelace formula needs the vertices in order along the boundary.

9.  **Drawing circles with unequal axis scales.** A circle looks like an ellipse unless the axes have equal scale (`set_aspect("equal")`).

10. **Trusting nearest neighbors in very high dimensions** without checking that distances still discriminate.

## Summary

A coordinate system describes points by numbers. In the Cartesian plane a point is an ordered pair, the plane has four quadrants, and the same ideas extend to three and to $`n`$ dimensions. The distance between two points follows from the Pythagorean theorem and generalizes to the Euclidean, Manhattan, and Chebyshev distances, which have different unit balls but all satisfy the triangle inequality. The midpoint and the interpolation formula $`(1 - t)P + tQ`$ describe points along a segment. Lines have the slope-intercept, point-slope, and standard forms; parallel lines have equal slopes and perpendicular lines have slopes that are negative reciprocals; the distance from a point to a line is $`\frac{|Ax_0 + By_0 - C|}{\sqrt{A^2 + B^2}}`$. A circle is $`(x - h)^2 + (y - k)^2 = r^2`$, recovered from the general form by completing the square, and a line meets a circle in zero, one, or two points. The shoelace formula gives polygon areas, and polar coordinates $`(r, \theta)`$ describe points by distance and angle, with `atan2` giving the correct angle in every quadrant.

In AI, feature vectors are points, so scaling decides who the neighbors are; decision boundaries are lines or hyperplanes and the signed distance to them measures confidence; mixup interpolates between examples; bounding boxes are compared by intersection over union; image coordinates have the origin at the top-left with rows growing downward; and distances in high-dimensional spaces lose contrast.

The next chapter studies inequalities and absolute values, which describe regions and distances on the number line.

### Key terms

coordinate system, Cartesian plane, axis, origin, ordered pair, quadrant, feature space; Euclidean, Manhattan, Chebyshev, Minkowski distance, triangle inequality; midpoint, linear interpolation, section formula; circle, ellipse, center, radius, tangent; slope, slope-intercept form, point-slope form, standard form, parallel, perpendicular; distance from a point to a line, foot of the perpendicular; shoelace formula, collinear; polar coordinates, `atan2`, image coordinates, normalized coordinates; bounding box, intersection over union; decision boundary, margin, mixup, $`k`$-nearest neighbors, curse of dimensionality, projection.

## Exercises

1.  In which quadrant (or on which axis) are $`(-3, 4)`$, $`(2, -1)`$, $`(0, 5)`$, and $`(-2, -5)`$?

2.  Find the distance between $`(1, 2)`$ and $`(4, 6)`$, between $`(-2, 3)`$ and $`(4, -1)`$, and between $`(1, 2, 3)`$ and $`(4, 6, 3)`$.

3.  Find the midpoint of $`(2, 4)`$ and $`(6, 8)`$, and of $`(-3, 5)`$ and $`(7, -1)`$.

4.  Find the point a quarter of the way from $`(2, 4)`$ to $`(6, 8)`$, the point dividing this segment in the ratio $`3 : 1`$, and the point dividing the segment from $`(0, 0)`$ to $`(10, 5)`$ in the ratio $`2 : 3`$.

5.  Compute the Manhattan, Euclidean, and Chebyshev distances between $`(-1, 3)`$ and $`(2, -1)`$.

6.  Is the point $`(0.8, 0.8)`$ inside the unit ball of the $`L_1`$, $`L_2`$, and $`L_\infty`$ distances (distance $`\le 1`$ from the origin)?

7.  Find the slope of the line through $`(1, 2)`$ and $`(4, 6)`$, and its equation in standard form.

8.  Write the line through $`(3, 4)`$ with slope $`2`$. Find the line through $`(0, 5)`$ parallel to it, and the line through $`(3, 4)`$ perpendicular to it.

9.  Are $`2x + 3y = 6`$ and $`4x + 6y = 1`$ parallel, identical, or intersecting? Are $`2x + 3y = 6`$ and $`3x - 2y = 1`$ perpendicular?

10. Find the distance from $`(3, 2)`$ to the line $`x + 2y = 4`$, and the foot of the perpendicular. Find the distance from the origin to $`3x + 4y = 12`$.

11. Find the intersection of $`y = 2x + 1`$ and $`y = -x + 4`$, and of $`2x + y = 7`$ and $`x - y = 2`$.

12. Find the center and radius of $`x^2 + y^2 - 4x + 6y - 12 = 0`$, and check that $`(5, 1)`$ lies on the circle.

13. Write the equation of the circle with center $`(-1, 2)`$ and radius $`3`$, in standard and in expanded form.

14. Find where the line $`y = x + 1`$ meets the circle $`x^2 + y^2 = 25`$. Does $`y = 9`$ meet it? Where does $`y = 5`$ meet it?

15. Are $`(3, 3)`$, $`(4, 3)`$, and $`(4, 4)`$ inside, on, or outside the circle $`x^2 + y^2 = 25`$?

16. Compute the area of the triangle $`(0,0)`$, $`(6,0)`$, $`(2,5)`$ with the shoelace formula, and show that $`(1,1)`$, $`(2,3)`$, $`(3,5)`$ are collinear.

17. Compute the area of the polygon $`(0,0)`$, $`(5,0)`$, $`(5,2)`$, $`(3,2)`$, $`(3,4)`$, $`(0,4)`$, and check it by splitting into rectangles.

18. Convert $`(3, 4)`$, $`(-1, -1)`$, and $`(0, -3)`$ to polar coordinates, and $`(r, \theta) = (2, 60^{\circ})`$ and $`(4, \pi)`$ to Cartesian coordinates.

19. An image has $`480`$ rows. Which Cartesian point $`(x, y)`$ corresponds to the pixel at row $`100`$, column $`30`$? Which (row, column) corresponds to $`(10, 0)`$?

20. Compute the IoU of $`(0,0,4,4)`$ with $`(2,2,6,6)`$, with $`(1,1,3,3)`$, and of $`(0,0,2,2)`$ with $`(2,0,4,2)`$.

21. A box $`(64, 48, 320, 240)`$ is in a $`640 \times 480`$ image. Give its normalized coordinates, its center, and its width and height in pixels.

22. A query $`(170, 50000)`$ has neighbors $`(180, 50100)`$ and $`(170, 52000)`$. Which is nearer in raw units? Which is nearer after dividing the features by $`(10, 10000)`$?

23. For the boundary $`\mathbf{w} = (1, 2)`$, $`b = -4`$, compute the signed distance of $`(3, 2)`$, $`(0, 0)`$, and $`(2, 1)`$. On which side of the boundary is each?

24. Apply mixup with $`\lambda = 0.7`$ to the inputs $`(1, 2)`$ and $`(5, 0)`$ with labels $`(1, 0)`$ and $`(0, 1)`$.

25. In the simulation of Section 8.7 the relative contrast was about $`135, 3.5, 0.41, 0.12`$ for $`d = 2, 10, 100, 1000`$. What does this say about nearest-neighbor search in high dimensions?

26. Find the coordinate of $`(3, 5)`$ along the unit vector $`\frac{1}{\sqrt{2}}(1, 1)`$ and along $`(1, 0)`$.

27. Check that $`L_\infty \le L_2 \le L_1`$ for the points $`(0, 0)`$ and $`(3, 4)`$.

28. **Challenge.** Show that the points equidistant from $`A = (0, 0)`$ and $`B = (4, 2)`$ form a line, find its equation, and show that it is perpendicular to $`AB`$ and passes through its midpoint.

### Answers to exercises

1.  $`(-3, 4)`$: II. $`(2, -1)`$: IV. $`(0, 5)`$: on the $`y`$-axis. $`(-2, -5)`$: III.

2.  $`5`$; $`\sqrt{36 + 16} = \sqrt{52} = 2\sqrt{13} \approx 7.21`$; $`\sqrt{9 + 16 + 0} = 5`$.

3.  $`(4, 6)`$; $`\left(\frac{-3 + 7}{2}, \frac{5 - 1}{2}\right) = (2, 2)`$.

4.  $`t = \frac{1}{4}`$: $`(3, 5)`$. Ratio $`3 : 1`$: $`t = \frac{3}{4}`$, giving $`(5, 7)`$. Ratio $`2 : 3`$ on $`(0,0)`$–$`(10,5)`$: $`t = \frac{2}{5}`$, giving $`(4, 2)`$.

5.  Differences $`3`$ and $`4`$: Manhattan $`7`$, Euclidean $`5`$, Chebyshev $`4`$.

6.  $`L_1`$: $`1.6 > 1`$, outside. $`L_2`$: $`\sqrt{1.28} \approx 1.131 > 1`$, outside. $`L_\infty`$: $`0.8 \le 1`$, inside.

7.  $`m = \frac{6 - 2}{4 - 1} = \frac{4}{3}`$; $`y - 2 = \frac{4}{3}(x - 1)`$ gives $`4x - 3y = -2`$.

8.  $`y - 4 = 2(x - 3)`$, so $`y = 2x - 2`$. Parallel through $`(0, 5)`$: $`y = 2x + 5`$. Perpendicular through $`(3, 4)`$: $`y - 4 = -\frac{1}{2}(x - 3)`$, so $`y = -\frac{x}{2} + 5.5`$.

9.  Both have slope $`-\frac{2}{3}`$, but the second is $`2x + 3y = 0.5`$, a different line: parallel and distinct. For $`3x - 2y = 1`$ the slope is $`\frac{3}{2}`$, and $`-\frac{2}{3} \cdot \frac{3}{2} = -1`$: perpendicular.

10. $`d = \frac{|3 + 4 - 4|}{\sqrt{5}} = \frac{3}{\sqrt{5}} \approx 1.342`$; foot $`(2.4, 0.8)`$. From the origin: $`\frac{|-12|}{5} = 2.4`$.

11. $`2x + 1 = -x + 4`$ gives $`x = 1`$, $`y = 3`$: $`(1, 3)`$. Adding $`2x + y = 7`$ and $`x - y = 2`$: $`3x = 9`$, $`x = 3`$, $`y = 1`$: $`(3, 1)`$.

12. $`(x - 2)^2 + (y + 3)^2 = 25`$: center $`(2, -3)`$, radius $`5`$. At $`(5, 1)`$: $`9 + 16 = 25`$.

13. $`(x + 1)^2 + (y - 2)^2 = 9`$; expanded: $`x^2 + y^2 + 2x - 4y - 4 = 0`$.

14. $`(3, 4)`$ and $`(-4, -3)`$. For $`y = 9`$: $`x^2 = -56`$, no intersection. For $`y = 5`$: $`x^2 = 0`$, one point $`(0, 5)`$: the line is tangent.

15. $`(3, 3)`$: $`18 < 25`$, inside. $`(4, 3)`$: $`25`$, on the circle. $`(4, 4)`$: $`32 > 25`$, outside.

16. $`\frac{1}{2}|0 \cdot (0 - 5) + 6 \cdot (5 - 0) + 2 \cdot (0 - 0)| = 15`$. For the three points the area is $`\frac{1}{2}|1(3 - 5) + 2(5 - 1) + 3(1 - 3)| = \frac{1}{2}|-2 + 8 - 6| = 0`$, so they are collinear.

17. The shoelace terms are $`0`$, $`10`$, $`4`$, $`6`$, $`12`$, $`0`$, whose sum is $`32`$, so the area is $`16`$. By rectangles: $`5 \times 2 + 3 \times 2 = 16`$.

18. $`(3, 4)`$: $`r = 5`$, $`\theta \approx 53.13^{\circ}`$. $`(-1, -1)`$: $`r = \sqrt{2}`$, $`\theta = -135^{\circ}`$ (or $`225^{\circ}`$). $`(0, -3)`$: $`r = 3`$, $`\theta = -90^{\circ}`$. $`(2, 60^{\circ}) \mapsto (1, \sqrt{3})`$. $`(4, \pi) \mapsto (-4, 0)`$.

19. $`(x, y) = (30, 479 - 100) = (30, 379)`$. For $`(10, 0)`$: row $`= 479 - 0 = 479`$, column $`10`$.

20. $`\frac{4}{16 + 16 - 4} = \frac{1}{7}`$; the second box is inside the first: $`\frac{4}{16} = 0.25`$; the last two boxes only touch along an edge, so the overlap has area $`0`$ and the IoU is $`0`$.

21. $`\left(\frac{64}{640}, \frac{48}{480}, \frac{320}{640}, \frac{240}{480}\right) = (0.1, 0.1, 0.5, 0.5)`$; center $`(192, 144)`$; width $`256`$, height $`192`$.

22. Raw: distances $`\approx 100.5`$ and $`2000`$, so $`(180, 50100)`$ is nearer. Scaled: $`\approx 1.00`$ and $`0.2`$, so $`(170, 52000)`$ is nearer; the ranking flips.

23. $`\frac{3 + 4 - 4}{\sqrt{5}} = +1.342`$; $`\frac{-4}{\sqrt{5}} = -1.789`$; $`\frac{2 + 2 - 4}{\sqrt{5}} = 0`$ (on the boundary). The positive side is the side where $`x_1 + 2x_2 > 4`$.

24. $`0.7 \cdot (1, 2) + 0.3 \cdot (5, 0) = (2.2, 1.4)`$ with label $`0.7 \cdot (1, 0) + 0.3 \cdot (0, 1) = (0.7, 0.3)`$.

25. In low dimensions the nearest and farthest points differ greatly; in $`1000`$ dimensions the farthest point is only about $`12\%`$ farther than the nearest, so “nearest” is not very informative, and distance-based methods become unreliable without dimensionality reduction or a better notion of similarity.

26. $`\frac{3 + 5}{\sqrt{2}} = 4\sqrt{2} \approx 5.66`$; along $`(1, 0)`$ the coordinate is $`3`$.

27. $`L_\infty = 4`$, $`L_2 = 5`$, $`L_1 = 7`$, and $`4 \le 5 \le 7`$.

28. $`x^2 + y^2 = (x - 4)^2 + (y - 2)^2`$ gives $`0 = -8x + 16 - 4y + 4`$, that is $`2x + y = 5`$. The midpoint $`(2, 1)`$ satisfies it ($`4 + 1 = 5`$). The slope of the line is $`-2`$ and the slope of $`AB`$ is $`\frac{1}{2}`$; their product is $`-1`$, so the line is perpendicular to $`AB`$. It is the perpendicular bisector of $`AB`$.

## References

- Stewart, J. (2015). *Precalculus: Mathematics for Calculus*. Cengage Learning.

- Larson, R., and Hostetler, R. P. (2013). *Precalculus with Limits*. Cengage Learning.

- Anton, H., Bivens, I., and Davis, S. (2013). *Calculus: Early Transcendentals*. Wiley.

- Beyer, K., Goldstein, J., Ramakrishnan, R., and Shaft, U. (1999). When is “nearest neighbor” meaningful? *Proceedings of the International Conference on Database Theory (ICDT)*, 217–235.

- Aggarwal, C. C., Hinneburg, A., and Keim, D. A. (2001). On the surprising behavior of distance metrics in high dimensional space. *ICDT*, 420–434.

- Zhang, H., Cisse, M., Dauphin, Y. N., and Lopez-Paz, D. (2018). mixup: Beyond empirical risk minimization. *International Conference on Learning Representations (ICLR)*.

- Everingham, M., et al. (2010). The PASCAL Visual Object Classes (VOC) challenge. *International Journal of Computer Vision*, 88(2), 303–338.

- Hunter, J. D. (2007). Matplotlib: A 2D graphics environment. *Computing in Science & Engineering*, 9(3), 90–95.

# Inequalities and Absolute Values

## Introduction

Equations say that two quantities are *equal*. Most real questions are looser: a speed must stay *below* a limit, a budget must not be *exceeded*, an accuracy must be *at least* $`90\%`$, and a measurement must be *within* a tolerance of its target. These are **inequalities**, and they describe ranges of acceptable values rather than single values. The **absolute value** supplies the language of distance and tolerance: “within $`0.3`$ of $`9.8`$” is the inequality $`|x - 9.8| \le 0.3`$.

Chapter 7 introduced the mechanics of solving inequalities and the interval notation for their solutions. This chapter goes further in three directions. We graph inequalities in two variables, where the solution is a region and a few inequalities define a feasible set for optimization. We study the absolute value in depth: its meaning as distance, its properties, and how to solve equations and inequalities that contain it. And we meet the inequalities that matter most in data science: the triangle inequality, the Cauchy–Schwarz inequality, and the ordering of the arithmetic, geometric, and harmonic means. They explain why cosine similarity lies between $`-1`$ and $`1`$, why the F1 score is smaller than the average of precision and recall, why an L1 penalty produces exact zeros, and what it means for two floating-point numbers to be “close”.

### Why start here?

Inequality reasoning goes wrong in quiet ways. Squaring both sides of a true inequality can make it false, and taking reciprocals reverses it. A “tolerance” of $`10^{-9}`$ means nothing next to zero unless it is an absolute tolerance. A mean squared error is dominated by a single outlier while a mean absolute error is not. Why does the median minimize the sum of absolute deviations while the mean minimizes the sum of squares? Why does the lasso set coefficients exactly to zero and ridge regression only shrinks them? The answers are in this chapter.

### What you will learn

By the end of this chapter you should be able to:

- state which operations preserve an inequality and which reverse or destroy it, and translate words such as “at least” and “no more than” into inequalities;

- graph a linear inequality in two variables, find the region defined by a system of them, and solve a small linear program by checking its corner points;

- define the absolute value as a distance, solve absolute-value equations and inequalities (including the special cases), and write “within a tolerance” as an inequality;

- prove and use the triangle inequality, the Cauchy–Schwarz inequality, and the inequality between the harmonic, geometric, and arithmetic means;

- explain and compute the L1, L2, and Huber losses, the effect of outliers, the soft-thresholding rule behind the lasso, and clipping;

- implement all of these in Python and use them to check models and constraints.

### How to read this chapter

The conventions are as before: blue boxes for definitions, gray for examples, green for AI connections, red for pitfalls. The chapter contains its own **code lab** (Section 9.7) with scripts and a notebook in the companion repository, and ends with exercises with answers.

## Linear Inequalities

### What is allowed

A **linear inequality** such as $`3x - 5 < 10`$ is solved like an equation, using the rules of Chapter 7: add or subtract the same number on both sides, and multiply or divide by a *positive* number, none of which changes the direction. Here $`3x < 15`$, so $`x < 5`$. Check two values: $`x = 3`$ gives $`3 \cdot 3 - 5 = 4 < 10`$ and $`x = 0`$ gives $`-5 < 10`$. Multiplying or dividing by a *negative* number reverses the inequality: from $`-2x + 7 \ge 1`$ we get $`-2x \ge -6`$ and so $`x \le 3`$.

It is just as important to know what is *not* allowed. Table <a href="#tab:ineqrules" data-reference-type="ref" data-reference="tab:ineqrules">9.1</a> lists the rules that students most often assume and that are false.

<div id="tab:ineqrules">

| **Claim** | **True?** | **Reason or counterexample** |
|:---|:---|:---|
| $`a < b \Rightarrow a + c < b + c`$ | always | adding preserves order |
| $`a < b`$ and $`c < d \Rightarrow a + c < b + d`$ | always | add the two inequalities |
| $`a < b`$ and $`c < d \Rightarrow a - c < b - d`$ | **false** | $`1 < 2`$ and $`3 < 10`$, but $`-2 > -8`$ |
| $`a < b,\ c > 0 \Rightarrow ac < bc`$ | true | positive factor |
| $`a < b,\ c < 0 \Rightarrow ac > bc`$ | reversed | negative factor flips it |
| $`0 < a < b \Rightarrow \frac{1}{a} > \frac{1}{b}`$ | reversed | $`2 < 5`$ but $`0.5 > 0.2`$ |
| $`a < b \Rightarrow a^2 < b^2`$ | **false** in general | $`-3 < 2`$ but $`9 > 4`$ |
| $`0 \le a < b \Rightarrow a^2 < b^2`$ | true | squaring needs non-negative numbers |

What can and cannot be done to an inequality.

</div>

### Words to inequalities

Modeling starts with reading the words precisely:

<div id="tab:words">

| **Words**                                | **Inequality**        |
|:-----------------------------------------|:----------------------|
| at least $`1000`$; no less than $`1000`$ | $`s \ge 1000`$        |
| at most $`100`$; no more than $`100`$    | $`v \le 100`$         |
| more than $`5`$; exceeds $`5`$           | $`x > 5`$             |
| less than $`5`$; below $`5`$             | $`x < 5`$             |
| between $`18`$ and $`65`$ inclusive      | $`18 \le a \le 65`$   |
| within $`0.3`$ of $`9.8`$                | $`|x - 9.8| \le 0.3`$ |

Translating words into inequalities.

</div>

### Compound inequalities

Two conditions can be joined by *and* or by *or*. A solution of an “and” inequality satisfies both parts, which gives the *intersection* of the two solution sets: $`2 < x + 1 \le 5`$ means $`x + 1 > 2`$ *and* $`x + 1 \le 5`$, so $`1 < x \le 4`$, that is $`(1, 4]`$. A solution of an “or” inequality satisfies at least one part, the *union*: $`x < -2`$ or $`x > 3`$ is $`(-\infty, -2) \cup (3, \infty)`$. A statement such as $`3 < x < 1`$, with an “and” that cannot be satisfied, has no solution at all.

## Graphing Inequalities

### One variable

On the number line, a solution set is drawn with an *open* circle for an excluded endpoint ($`<`$ or $`>`$) and a *filled* circle for an included one ($`\le`$ or $`\ge`$), as in Chapter 7: $`x \ge 2`$ is a filled dot at $`2`$ with the line shaded to the right, and $`x < -3`$ is an open circle at $`-3`$ with the line shaded to the left.

### Two variables: half-planes

An inequality in two variables, such as $`y < 2x + 1`$, describes a region of the plane. The recipe has three steps. **(1)** Draw the boundary line $`y = 2x + 1`$, *dashed* for a strict inequality ($`<`$, $`>`$) and *solid* if the line itself is included ($`\le`$, $`\ge`$). **(2)** Pick a **test point** that is not on the line, and check whether it satisfies the inequality. **(3)** Shade the side that contains the test point if it does, and the other side if it does not.

For $`y < 2x + 1`$ the test point $`(0, 0)`$ gives $`0 < 1`$, which is true, so we shade the side containing the origin, the region below the line (Figure <a href="#fig:halfplane" data-reference-type="ref" data-reference="fig:halfplane">9.1</a>). Check some more points. The point $`(1, 2)`$ gives $`2 < 3`$: it is *below* the line and is a solution. The point $`(1, 3)`$ gives $`3 < 3`$, which is false: it is *on* the line, and the line is excluded by the strict inequality. The point $`(1, 4)`$ is above the line and fails. If we change the inequality to $`y \le 2x + 1`$, the line becomes part of the solution and $`(1, 3)`$ is included.

<figure id="fig:halfplane" data-latex-placement="H">
<p>*[Figure omitted in the Markdown version; see the PDF.]*</p>
<figcaption>The solution of <span class="math inline"><em>y</em> &lt; 2<em>x</em> + 1</span> is the region below the dashed line. Points on the line are not solutions.</figcaption>
</figure>

### Systems of inequalities and feasible regions

A solution of a *system* must satisfy every inequality, so the solution region is the intersection of the half-planes. The system $`x + y \le 5`$, $`x \ge 0`$, $`y \ge 0`$ describes a triangle, and the point $`(1, 1)`$ satisfies all three while $`(3, 3)`$ violates the first. The region of points that satisfy all the constraints is called the **feasible region**.

Many resource problems are of this kind. Suppose we plan $`a`$ training runs of a small model and $`b`$ runs of a large one. A time budget gives $`a + b \le 5`$ and a memory budget gives $`2a + 3b \le 12`$, with $`a, b \ge 0`$, and the benefit of a plan is $`3a + 4b`$. The feasible region is the polygon of Figure <a href="#fig:lp" data-reference-type="ref" data-reference="fig:lp">9.2</a>. Its **corner points** (vertices) are found by intersecting boundary lines in pairs, as in Chapter 5: $`(0, 0)`$, $`(5, 0)`$, $`(0, 4)`$, and the intersection of $`a + b = 5`$ with $`2a + 3b = 12`$, which is $`(3, 2)`$. A linear objective over such a region reaches its maximum at a corner, so it is enough to evaluate it there:
``` math
(0,0) \mapsto 0, \qquad (5,0) \mapsto 15, \qquad (0,4) \mapsto 16, \qquad (3,2) \mapsto 17.
```
The best plan is $`(3, 2)`$ with value $`17`$. Changing the objective changes the winner: for $`5a + b`$ the best corner is $`(5, 0)`$ with value $`25`$. This graphical method is the basis of **linear programming**.

<figure id="fig:lp" data-latex-placement="H">
<p>*[Figure omitted in the Markdown version; see the PDF.]*</p>
<figcaption>The feasible region of <span class="math inline"><em>a</em> + <em>b</em> ≤ 5</span>, <span class="math inline">2<em>a</em> + 3<em>b</em> ≤ 12</span>, <span class="math inline"><em>a</em>, <em>b</em> ≥ 0</span>. The dashed line <span class="math inline">3<em>a</em> + 4<em>b</em> = 17</span> touches the region only at the corner <span class="math inline">(3, 2)</span>.</figcaption>
</figure>

## Absolute Value Concepts

### Definition and meaning

> **Definition: Absolute value**
>
> The **absolute value** of a real number is its distance from zero on the number line:
> ``` math
> |x| = \begin{cases} x & \text{if } x \ge 0, \\ -x & \text{if } x < 0. \end{cases}
> ```
> The distance between two numbers $`a`$ and $`b`$ is $`|a - b|`$.

So $`|3| = 3`$, $`|-3| = 3`$, and $`|3 - 8| = 5`$. The absolute value is never negative, and $`|x| = 0`$ only for $`x = 0`$. The key geometric reading, which makes every problem in this section easy, is: $`|x - a|`$ is the distance between $`x`$ and $`a`$. Then $`|x - 2| < 3`$ means “$`x`$ is closer than $`3`$ to $`2`$”, and $`|x - 2| > 3`$ means “$`x`$ is farther than $`3`$ from $`2`$”.

Three algebraic properties hold for all real numbers:
``` math
|ab| = |a|\,|b|, \qquad \left|\frac{a}{b}\right| = \frac{|a|}{|b|} \ (b \ne 0), \qquad \sqrt{a^2} = |a|.
```
The last one is a warning that $`\sqrt{x^2} = x`$ is false for negative $`x`$. Another warning: in general $`|a + b| \neq |a| + |b|`$, which leads to the triangle inequality (Section 9.5).

### Absolute-value equations

To solve $`|ax + b| = c`$ we use the distance reading. If $`c > 0`$, the expression $`ax + b`$ is at distance $`c`$ from zero, so it equals $`c`$ or $`-c`$: two solutions. If $`c = 0`$ there is one solution, $`ax + b = 0`$. If $`c < 0`$ there is *no solution*, because a distance cannot be negative.

- $`|x| = 4`$ gives $`x = 4`$ or $`x = -4`$.

- $`|x - 2| = 3`$ gives $`x - 2 = 3`$ or $`x - 2 = -3`$, so $`x = 5`$ or $`x = -1`$.

- $`|2x + 1| = 7`$ gives $`2x + 1 = 7`$ or $`2x + 1 = -7`$, so $`x = 3`$ or $`x = -4`$.

- $`|3x - 6| = 0`$ gives the single solution $`x = 2`$; $`|x + 3| = -2`$ has none.

If both sides contain absolute values, $`|A| = |B|`$ means $`A = B`$ or $`A = -B`$: for $`|x - 3| = |2x + 1|`$ we get $`x - 3 = 2x + 1`$, so $`x = -4`$, or $`x - 3 = -(2x + 1)`$, so $`x = \frac{2}{3}`$. Check $`x = -4`$: $`|-7| = |-7|`$.

### Absolute-value inequalities

The geometric reading gives the rules directly (for $`r > 0`$):
``` math
|x - a| < r \iff a - r < x < a + r, \qquad |x - a| > r \iff x < a - r \ \text{or}\ x > a + r.
```
The first is an interval of “all points within $`r`$ of $`a`$”, an “and” condition; the second is two rays, an “or” condition. The versions with $`\le`$ and $`\ge`$ include the endpoints. Figure <a href="#fig:abs" data-reference-type="ref" data-reference="fig:abs">9.3</a> shows this for $`|x - 2| < 3`$, whose solution is $`(-1, 5)`$.

<figure id="fig:abs" data-latex-placement="H">
<p>*[Figure omitted in the Markdown version; see the PDF.]*</p>
<figcaption>The graph of <span class="math inline"><em>y</em> = |<em>x</em> − 2|</span> is a V with its vertex at <span class="math inline"><em>x</em> = 2</span>. The inequality <span class="math inline">|<em>x</em> − 2| &lt; 3</span> holds where the V lies below the line <span class="math inline"><em>y</em> = 3</span>, that is, for <span class="math inline">−1 &lt; <em>x</em> &lt; 5</span>.</figcaption>
</figure>

Three special cases deserve attention:

- $`|x| < -1`$ has **no solution**, while $`|x| > -1`$ is true for **all** real numbers (a distance is always larger than a negative number).

- $`|x - 3| \le 0`$ has the single solution $`x = 3`$, and $`|x| > 0`$ means $`x \neq 0`$.

- The inequality $`|ax + b| < c`$ with $`a < 0`$ is solved the same way; the endpoints simply come out in reverse order.

> **Example: More absolute-value inequalities**
>
> \(a\) $`|2x - 1| \le 5`$ means $`-5 \le 2x - 1 \le 5`$, so $`-4 \le 2x \le 6`$ and $`-2 \le x \le 3`$, that is $`[-2, 3]`$.\
> (b) $`|x + 4| > 1`$ means $`x + 4 > 1`$ or $`x + 4 < -1`$, so $`x > -3`$ or $`x < -5`$: $`(-\infty, -5) \cup (-3, \infty)`$.\
> (c) $`|-2x + 1| \ge 3`$ means $`-2x + 1 \ge 3`$ or $`-2x + 1 \le -3`$, so $`x \le -1`$ or $`x \ge 2`$ (dividing by $`-2`$ reverses each inequality): $`(-\infty, -1] \cup [2, \infty)`$.

### Absolute-value functions

The graph of $`y = |x|`$ is a V with its vertex at the origin. The transformations of Chapter 6 apply: $`y = |x - 2|`$ is the V shifted right by $`2`$, and $`y = -2|x + 1| + 3`$ is the V shifted left by $`1`$, stretched by $`2`$, reflected, and shifted up by $`3`$, so it is an upside-down V with vertex $`(-1, 3)`$. In two variables the region $`|x| + |y| \le 1`$ is the diamond of points whose Manhattan distance from the origin is at most $`1`$, the unit ball of the $`L_1`$ distance of Chapter 8.

> **Common Pitfall: The “or” and the “and”**
>
> $`|x| < 2`$ is an *and*: $`-2 < x < 2`$, one interval. $`|x| > 2`$ is an *or*: $`x < -2`$ or $`x > 2`$, two rays. Writing $`-2 > x > 2`$ for the second is wrong, since no number is both below $`-2`$ and above $`2`$. Another frequent mistake is to “split” an inequality without flipping the sign on the negative branch: $`|x + 4| > 1`$ gives $`x + 4 < -1`$ (not $`x + 4 < 1`$) on that branch.

## Fundamental Inequalities

Besides inequalities we can solve, there are inequalities that are *always true* and that are used to prove things.

### The triangle inequality

For all real numbers $`a`$ and $`b`$,
``` math
|a + b| \le |a| + |b|, \qquad \bigl||a| - |b|\bigr| \le |a - b|.
```
The first is the **triangle inequality**. Its proof is short: the inequalities $`-|a| \le a \le |a|`$ and $`-|b| \le b \le |b|`$ add up to $`-(|a| + |b|) \le a + b \le |a| + |b|`$, which says exactly that $`|a + b| \le |a| + |b|`$. Equality holds when $`a`$ and $`b`$ have the same sign: $`|3 + 4| = 7 = |3| + |4|`$, while $`|3 + (-4)| = 1 < 7`$. The second form, the *reverse triangle inequality*, follows by writing $`|a| = |(a - b) + b| \le |a - b| + |b|`$ and exchanging the roles of $`a`$ and $`b`$. In vectors, the triangle inequality $`\|\mathbf{a} + \mathbf{b}\| \le \|\mathbf{a}\| + \|\mathbf{b}\|`$ is what makes the distances of Chapter 8 genuine distances: a detour is never shorter than the direct route.

### The Cauchy–Schwarz inequality

For vectors $`\mathbf{a}`$ and $`\mathbf{b}`$ in any dimension,
``` math
|\mathbf{a}\cdot\mathbf{b}| \le \|\mathbf{a}\|\,\|\mathbf{b}\|.
```
In two dimensions it follows from an algebraic identity (Chapter 7): expanding both sides shows that
``` math
(a_1^2 + a_2^2)(b_1^2 + b_2^2) = (a_1 b_1 + a_2 b_2)^2 + (a_1 b_2 - a_2 b_1)^2 .
```
The last term is a square and therefore non-negative, so $`(a_1 b_1 + a_2 b_2)^2 \le (a_1^2 + a_2^2)(b_1^2 + b_2^2)`$, and taking square roots gives the inequality. Equality holds exactly when the vectors are parallel. For $`\mathbf{a} = (1, 2)`$ and $`\mathbf{b} = (3, 4)`$: $`\mathbf{a}\cdot\mathbf{b} = 11`$ and $`\|\mathbf{a}\|\|\mathbf{b}\| = \sqrt{5} \cdot 5 \approx 11.18`$.

> **AI Connection: Why cosine similarity lies between $`-1`$ and $`1`$**
>
> The **cosine similarity** of two vectors, $`\frac{\mathbf{a}\cdot\mathbf{b}}{\|\mathbf{a}\|\|\mathbf{b}\|}`$, is used to compare embeddings of words, documents, and images. Dividing the Cauchy–Schwarz inequality by $`\|\mathbf{a}\|\|\mathbf{b}\|`$ shows at once that it always lies in $`[-1, 1]`$: it is $`1`$ for parallel vectors in the same direction, $`-1`$ for opposite directions, and $`0`$ for perpendicular vectors. For $`\mathbf{a} = (1, 2)`$ and $`\mathbf{b} = (2, -1)`$ it is $`0`$, and for $`\mathbf{a}`$ and $`-2\mathbf{a} = (-2, -4)`$ it is $`-1`$.

### Means: harmonic, geometric, arithmetic

For two positive numbers $`a`$ and $`b`$ the **arithmetic mean** is $`\frac{a + b}{2}`$, the **geometric mean** is $`\sqrt{ab}`$, and the **harmonic mean** is $`\frac{2ab}{a + b}`$, and they always satisfy
``` math
\text{HM} \le \text{GM} \le \text{AM}, \qquad \text{with equality only if } a = b.
```
The second inequality comes from the fact that the square $`(\sqrt{a} - \sqrt{b})^2 \ge 0`$ expands to $`a - 2\sqrt{ab} + b \ge 0`$, that is $`\frac{a + b}{2} \ge \sqrt{ab}`$. The first follows from $`\text{HM} = \frac{\text{GM}^2}{\text{AM}}`$ and $`\text{AM} \ge \text{GM}`$. For $`2`$ and $`8`$ the three means are $`3.2`$, $`4`$, and $`5`$.

> **AI Connection: The F1 score punishes imbalance**
>
> The F1 score of Chapter 3 is the *harmonic* mean of precision $`P`$ and recall $`R`$. With $`P = 0.8`$ and $`R = \frac{2}{3}`$ the three means are $`\text{HM} = 0.727`$, $`\text{GM} = 0.730`$, and $`\text{AM} = 0.733`$, in the order above. The gap grows when the two numbers are unequal: for $`P = 0.99`$ and $`R = 0.01`$ (a classifier that flags almost nothing, but flags correctly) the arithmetic mean is a respectable-looking $`0.5`$, while the F1 score is only $`0.02`$. Because $`\text{HM} \le \text{AM}`$, F1 can never be better than the plain average, and it is dominated by the weaker of the two numbers.

## Applications in AI

### Tolerance and approximate equality

Because floating-point numbers carry rounding errors (Chapter 1), we test “equality” with an absolute-value inequality. The test used by Python’s `math.isclose` is
``` math
|a - b| \le \max\bigl(\text{rel\_tol}\cdot\max(|a|, |b|),\ \text{abs\_tol}\bigr),
```
with a relative tolerance (default $`10^{-9}`$) and an absolute tolerance (default $`0`$). The relative part scales with the size of the numbers and cannot work near zero: for $`b = 0`$ the right side is $`0`$ unless an absolute tolerance is given, so `isclose(1e-12, 0.0)` is false and `isclose(1e-12, 0.0, abs_tol=1e-9)` is true. NumPy’s `numpy.isclose` uses $`|a - b| \le \text{atol} + \text{rtol}\cdot|b|`$ with defaults $`\text{rtol} = 10^{-5}`$ and $`\text{atol} = 10^{-8}`$, which is *not symmetric* in $`a`$ and $`b`$: with $`\text{rtol} = 0.6`$ and $`\text{atol} = 0`$, `isclose(1, 2)` is true ($`1 \le 0.6 \cdot 2`$) but `isclose(2, 1)` is false ($`1 > 0.6 \cdot 1`$). The same inequalities define stopping rules: training stops when the loss changes by less than a tolerance, $`|L_t - L_{t-1}| < \varepsilon`$, for several steps in a row.

### Absolute versus squared error

A loss function measures an error $`e = y - \hat{y}`$. Two natural choices are the absolute error $`|e|`$ (L1) and the squared error $`e^2`$ (L2). The mean absolute error (MAE) and mean squared error (MSE) are their averages. Squaring *amplifies large errors*: the errors $`0.1`$, $`-0.2`$, $`0.1`$, $`8`$ give $`\text{MAE} = 2.1`$ and $`\text{MSE} = 16.015`$, and one outlier contributes $`64`$ of the total $`64.06`$ to the sum of squares, so the MSE is almost entirely the outlier. Without it, $`\text{MAE} = 0.133`$ and $`\text{MSE} = 0.02`$.

This has a statistical meaning. The value $`c`$ that minimizes the sum of squared deviations $`\sum (x_i - c)^2`$ is the **mean**, and the value that minimizes the sum of absolute deviations $`\sum |x_i - c|`$ is the **median**. For the data $`1, 2, 3, 4, 100`$ the mean is $`22`$ and the median is $`3`$; the sums of absolute deviations are $`101`$ at $`c = 3`$ and $`156`$ at $`c = 22`$. Fitting with the L1 loss is therefore *robust* to outliers, while the L2 loss follows them.

The **Huber loss** is a compromise: quadratic for small errors and linear for large ones,
``` math
L_\delta(e) = \begin{cases} \frac{1}{2}e^2 & \text{if } |e| \le \delta, \\ \delta\left(|e| - \frac{1}{2}\delta\right) & \text{if } |e| > \delta. \end{cases}
```
The two pieces agree at $`|e| = \delta`$ (both equal $`\frac{1}{2}\delta^2`$). For $`\delta = 1`$ the errors $`0.5`$ and $`3`$ cost $`0.125`$ and $`2.5`$, instead of $`0.25`$ and $`9`$ for the squared error. Figure <a href="#fig:losses" data-reference-type="ref" data-reference="fig:losses">9.4</a> compares the three losses.

<figure id="fig:losses" data-latex-placement="H">
<p>*[Figure omitted in the Markdown version; see the PDF.]*</p>
<figcaption>Squared, absolute, and Huber losses. The square grows fastest and is dominated by large errors; the Huber loss follows the square near zero and the absolute value in the tails.</figcaption>
</figure>

### L1 and L2 regularization: why the lasso gives zeros

**Regularization** adds a penalty on the size of the weights to the loss. The **lasso** adds the L1 penalty $`\lambda\sum|w_i|`$, and **ridge regression** adds the L2 penalty $`\frac{\lambda}{2}\sum w_i^2`$. To see how they behave, take the simplest case of a single weight whose unpenalized optimum is $`z`$, so that the objective is $`\frac{1}{2}(w - z)^2`$ plus the penalty.

##### Ridge.

Expand and complete the square (Chapter 7): $`\frac{1}{2}(w - z)^2 + \frac{\lambda}{2}w^2 = \frac{1 + \lambda}{2}\left(w - \frac{z}{1 + \lambda}\right)^2 + \text{const}`$. The minimum is at $`w = \frac{z}{1 + \lambda}`$: the weight is *shrunk proportionally*, but it is never exactly zero unless $`z = 0`$.

##### Lasso.

Split by the sign of $`w`$. For $`w \ge 0`$ the objective is $`\frac{1}{2}(w - z)^2 + \lambda w = \frac{1}{2}\bigl(w - (z - \lambda)\bigr)^2 + \text{const}`$, which is smallest at $`w = z - \lambda`$ if that is non-negative and otherwise at the boundary $`w = 0`$. For $`w < 0`$ the objective is $`\frac{1}{2}\bigl(w - (z + \lambda)\bigr)^2 + \text{const}`$, smallest at $`w = z + \lambda`$ if that is negative and otherwise at $`0`$. Combining the cases gives the **soft-thresholding** rule
``` math
w^{*} = \operatorname{sign}(z)\,\max\bigl(|z| - \lambda,\ 0\bigr).
```
For $`|z| \le \lambda`$ the answer is *exactly zero*; for larger $`|z|`$ the weight is moved toward zero by $`\lambda`$. With $`\lambda = 1`$ the values $`z = 3, 0.5, -2.5, 1`$ become $`2, 0, -1.5, 0`$ under the lasso and $`1.5, 0.25, -1.25, 0.5`$ under ridge (Figure <a href="#fig:threshold" data-reference-type="ref" data-reference="fig:threshold">9.5</a>). The kink of $`|w|`$ at zero is what makes the lasso produce **sparse** models: a feature whose evidence $`|z|`$ is smaller than the price $`\lambda`$ is dropped from the model entirely.

<figure id="fig:threshold" data-latex-placement="H">
<p>*[Figure omitted in the Markdown version; see the PDF.]*</p>
<figcaption>The lasso sets every <span class="math inline"><em>z</em></span> with <span class="math inline">|<em>z</em>| ≤ 1</span> to exactly zero and moves the others toward zero by <span class="math inline">1</span>; ridge only shrinks every <span class="math inline"><em>z</em></span> by the same factor.</figcaption>
</figure>

### Margins and constraints

Classifiers are defined by inequality constraints. The support vector machine requires $`y_i(\mathbf{w}\cdot\mathbf{x}_i + b) \ge 1`$ for every training point (Chapter 7). By the distance-to-a-line formula of Chapter 8, a point on the margin line $`\mathbf{w}\cdot\mathbf{x} + b = 1`$ is at distance $`\frac{1}{\|\mathbf{w}\|}`$ from the boundary, so the strip between the two margin lines has width $`\frac{2}{\|\mathbf{w}\|}`$. Maximizing the margin therefore means *minimizing* $`\|\mathbf{w}\|`$ subject to the constraints. For $`\mathbf{w} = (1, 1)`$ the width is $`\frac{2}{\sqrt{2}} \approx 1.414`$, and for $`\mathbf{w} = (2, 2)`$ it is $`0.707`$: a larger weight vector means a narrower margin.

### Clipping

A **clipping** operation forces a value into an interval, which is an inequality constraint enforced in code: $`\text{clip}(x, \ell, u) = \min\bigl(\max(x, \ell), u\bigr)`$ satisfies $`\ell \le \text{clip}(x, \ell, u) \le u`$. In reinforcement learning, *reward clipping* to $`[-1, 1]`$ keeps the scale of the learning signal stable: the rewards $`-5, -0.3, 0.8, 12`$ become $`-1, -0.3, 0.8, 1`$. (This stabilizes learning; it is not a safety guarantee. Constraints on safety are modeled separately, as conditions that an expected cost must stay below a limit.) In deep learning, *gradient clipping* limits the size of an update. If the gradient is $`(3, 4)`$, with norm $`5`$, and the maximum allowed norm is $`1`$, it is scaled by $`\frac{1}{5}`$ to $`(0.6, 0.8)`$; a gradient that is already short is left unchanged.

### Intervals as absolute-value statements

A result reported as “$`0.82 \pm 0.03`$” is the inequality $`|p - 0.82| \le 0.03`$, that is, the interval $`[0.79, 0.85]`$. Whether a hypothesized value is compatible with the estimate is the question of whether it lies in the interval: $`0.80`$ is, $`0.86`$ is not. Confidence intervals, error bars, and tolerance bands in later chapters are all of this kind.

### Putting it together

<div id="tab:concepts9">

| **Concept** | **Mathematical idea** | **Where it appears in AI** |
|:---|:---|:---|
| Feasible region | intersection of half-planes | resource limits, linear programs |
| $`|x - a| < r`$ | within a distance of $`a`$ | tolerances, intervals, `isclose` |
| Triangle inequality | $`|a + b| \le |a| + |b|`$ | distances, norms |
| Cauchy–Schwarz | $`|\mathbf{a}\cdot\mathbf{b}| \le \|\mathbf{a}\|\|\mathbf{b}\|`$ | cosine similarity in $`[-1, 1]`$ |
| HM $`\le`$ GM $`\le`$ AM | ordering of means | F1 score versus average |
| L1 versus L2 loss | $`|e|`$ versus $`e^2`$ | robustness to outliers, median versus mean |
| Soft thresholding | $`\operatorname{sign}(z)\max(|z| - \lambda, 0)`$ | lasso, sparse models |
| Margin constraint | $`y(\mathbf{w}\cdot\mathbf{x} + b) \ge 1`$ | support vector machines |
| Clipping | $`\ell \le x \le u`$ | reward and gradient clipping |

Concepts of Chapter 9 and their roles in AI.

</div>

## Code Lab: Inequalities and Absolute Values in Python

This lab turns the chapter into running code. You need Python 3.10 or newer and NumPy. The complete scripts (`lab1_inequalities.py` to `lab4_inequalities_in_ai.py`) and a Jupyter notebook are in the companion repository, in the folder `ch09_inequalities_absolute_values/`. Predict each output before you run the code.

### Lab 1: Inequalities, half-planes, and a linear program

First, the rules that fail, and membership in a region described by constraints $`(a, b, c, \text{op})`$ meaning $`ax + by \;\text{op}\; c`$:

    import operator
    OPS = {"<": operator.lt, "<=": operator.le, ">": operator.gt, ">=": operator.ge}

    def satisfies(point, constraints):
        x, y = point
        return all(OPS[op](a * x + b * y, c) for a, b, c, op in constraints)

    print((-3) ** 2 < 2 ** 2)             # False: -3 < 2 but 9 > 4
    print(1 / 2 > 1 / 5)                  # True:  2 < 5 but the reciprocals reverse

    below = [(2, -1, -1, ">")]            # y < 2x + 1  is  2x - y > -1
    for p in ((0, 0), (1, 2), (1, 3), (1, 4)):
        print(p, satisfies(p, below))     # True True False False
    print(satisfies((1, 3), [(2, -1, -1, ">=")]))     # True: on the line, allowed

Next the linear program of Section 9.3, solved exactly by intersecting every pair of boundary lines, keeping the feasible intersections, and evaluating the objective at each:

    from fractions import Fraction
    from itertools import combinations

    def solve_2x2(l1, l2):
        (a1, b1, c1), (a2, b2, c2) = l1, l2
        det = Fraction(a1) * b2 - Fraction(a2) * b1
        if det == 0:
            return None                                   # parallel lines
        return ((c1 * Fraction(b2) - c2 * Fraction(b1)) / det,
                (a1 * Fraction(c2) - a2 * Fraction(c1)) / det)

    def feasible_vertices(lines):                         # constraints a x + b y <= c
        pts = set()
        for l1, l2 in combinations(lines, 2):
            p = solve_2x2(l1, l2)
            if p and all(a * p[0] + b * p[1] <= c for a, b, c in lines):
                pts.add(p)
        return sorted(pts)

    cons = [(1, 1, 5), (2, 3, 12), (-1, 0, 0), (0, -1, 0)]   # last two: a, b >= 0
    for x, y in feasible_vertices(cons):
        print((str(x), str(y)), 3 * x + 4 * y)
    # ('0','0') 0   ('0','4') 16   ('3','2') 17   ('5','0') 15

### Lab 2: Absolute values and tolerance

    import math
    from fractions import Fraction

    def solve_abs_equation(a, b, c):                 # |a x + b| = c
        a, b, c = Fraction(a), Fraction(b), Fraction(c)
        if c < 0:
            return []                                # a distance is never negative
        if a == 0:
            return "all real numbers" if abs(b) == c else []
        return sorted({(c - b) / a, (-c - b) / a})

    print(solve_abs_equation(1, -2, 3))     # [Fraction(-1, 1), Fraction(5, 1)]
    print(solve_abs_equation(2, 1, 0))      # [Fraction(-1, 2)]
    print(solve_abs_equation(1, 3, -2))     # []

    def within_tolerance(x, target, rel=0.0, abs_tol=0.0):
        return abs(x - target) <= max(rel * max(abs(x), abs(target)), abs_tol)

    print(within_tolerance(0.1 + 0.2, 0.3, rel=1e-9))               # True
    print(within_tolerance(1e-12, 0.0, rel=1e-9))                   # False
    print(within_tolerance(1e-12, 0.0, rel=1e-9, abs_tol=1e-9))     # True

    import numpy as np
    print(math.isclose(1, 2, rel_tol=0.6))                          # True
    print(np.isclose(1, 2, rtol=0.6, atol=0), np.isclose(2, 1, rtol=0.6, atol=0))
    # True False     NumPy's test is not symmetric

Properties of the absolute value, tested at random points, and the Cauchy–Schwarz inequality:

    import random
    rng = random.Random(0)
    pairs = [(rng.uniform(-9, 9), rng.uniform(-9, 9)) for _ in range(1000)]
    print(all(abs(a + b) <= abs(a) + abs(b) + 1e-12 for a, b in pairs))        # True
    print(all(abs(abs(a) - abs(b)) <= abs(a - b) + 1e-12 for a, b in pairs))   # True

    a, b = np.array([1.0, 2.0]), np.array([3.0, 4.0])
    print(a @ b, np.linalg.norm(a) * np.linalg.norm(b))     # 11.0 11.180339887498949
    print(a @ b / (np.linalg.norm(a) * np.linalg.norm(b)))  # 0.9838699100999074

### Lab 3: Losses, regularization, and clipping

    errors = np.array([0.1, -0.2, 0.1, 8.0])
    print(np.mean(np.abs(errors)), np.mean(errors ** 2))          # 2.1 16.015

    def huber(e, delta=1.0):
        e = np.asarray(e, float)
        return np.where(np.abs(e) <= delta, 0.5 * e ** 2, delta * (np.abs(e) - 0.5 * delta))

    print(huber([0.5, 1.0, 3.0, -3.0]))                           # [0.125 0.5 2.5 2.5]

    data = np.array([1, 2, 3, 4, 100.0])
    grid = np.linspace(0, 100, 100001)
    l1 = np.abs(data[:, None] - grid).sum(0)
    l2 = ((data[:, None] - grid) ** 2).sum(0)
    print(data.mean(), np.median(data))                           # 22.0 3.0
    print(grid[l1.argmin()], grid[l2.argmin()])                   # 3.0 22.0

The soft-thresholding rule of the lasso against ridge shrinkage, verified by brute-force search:

    def soft_threshold(z, lam):
        z = np.asarray(z, float)
        return np.sign(z) * np.maximum(np.abs(z) - lam, 0.0) + 0.0

    zs = np.array([-2.5, -1.0, -0.5, 0.0, 0.5, 1.0, 3.0])
    print(soft_threshold(zs, 1.0))          # [-1.5  0.  0.  0.  0.  0.  2.]
    print(zs / (1 + 1.0))                   # ridge: [-1.25 -0.5 -0.25 0. 0.25 0.5 1.5]

    w = np.linspace(-5, 5, 100001)
    for z in (3.0, 0.5):
        objective = 0.5 * (w - z) ** 2 + 1.0 * np.abs(w)
        print(z, w[objective.argmin()], soft_threshold(z, 1.0))   # 3.0 2.0 2.0  /  0.5 0.0 0.0

Clipping a reward to an interval, and a gradient to a maximum norm:

    clip = lambda x, lo, hi: np.minimum(np.maximum(x, lo), hi)
    print(clip(np.array([-5, -0.3, 0.8, 12.0]), -1, 1))   # [-1.  -0.3  0.8  1. ]

    def clip_by_norm(g, c):
        g = np.asarray(g, float)
        n = np.linalg.norm(g)
        return g if n <= c else g * (c / n)

    print(clip_by_norm([3.0, 4.0], 1.0), clip_by_norm([0.3, 0.4], 1.0))
    # [0.6 0.8] [0.3 0.4]

### Lab 4: Inequalities in AI

    def margins(w, b, X, y):
        return np.asarray(y, float) * (np.asarray(X, float) @ np.asarray(w, float) + b)

    X, y = [(3, 2), (1, 1), (2, 1.5), (4, 1)], [+1, -1, +1, +1]
    print(margins((1, 1), -3, X, y))                   # [2.  1.  0.5 2. ]  (0.5 violates)
    print(2 / np.linalg.norm((1, 1)), 2 / np.linalg.norm((2, 2)))   # 1.414... 0.707...

    def means(a, b):                                   # harmonic, geometric, arithmetic
        return 2 * a * b / (a + b), math.sqrt(a * b), (a + b) / 2

    print(means(0.8, 2 / 3))        # (0.7273, 0.7303, 0.7333): HM <= GM <= AM
    print(means(0.99, 0.01))        # (0.0198, 0.0995, 0.5)

    def should_stop(losses, tol=1e-3, patience=3):
        if len(losses) <= patience:
            return False
        recent = losses[-(patience + 1):]
        return all(abs(a - b) < tol for a, b in zip(recent, recent[1:]))

    losses = [1.0, 0.5, 0.25, 0.126, 0.0635, 0.0634, 0.06345, 0.0634]
    print([t for t in range(1, 9) if should_stop(losses[:t])][0])   # 8: stop after 8 epochs

> **AI Connection: What the lab shows**
>
> Inequalities are checked, not just solved: random testing exposes false rules, a brute-force grid confirms the soft-thresholding formula, and an exact vertex search finds a linear-program optimum with no rounding. The absolute value then appears in every guise: tolerance, loss, penalty, margin, and similarity.

### Lab exercises

1.  **(Basic)** Write `in_region(point, constraints)` for constraints $`(a, b, c, \text{op})`$, and test it on the triangle $`x + y \le 5`$, $`x, y \ge 0`$ and on the strict half-plane $`y < 2x + 1`$, including points on the boundary.

2.  **(Applied)** Write `solve_abs_equation(a, b, c)` returning the exact solutions of $`|ax + b| = c`$, with the special cases $`c < 0`$, $`c = 0`$, and $`a = 0`$.

3.  **(Applied)** Write `within_tolerance(x, target, rel, abs_tol)` and show that it agrees with `math.isclose` on thousands of random pairs. Explain what goes wrong at $`\text{target} = 0`$ without an absolute tolerance.

4.  **(Applied)** Write `soft_threshold(z, lam)` for numbers and arrays, and check it against a grid search of $`\frac{1}{2}(w - z)^2 + \lambda|w|`$. Why is the output exactly zero for $`|z| \le \lambda`$?

5.  **(Coding)** Write a vectorized `huber(e, delta)` and check that its two pieces agree at $`|e| = \delta`$ and that it never exceeds $`\frac{1}{2}e^2`$.

6.  **(Challenge)** Write `solve_abs_inequality(a, b, c, op)` returning the solution set of $`|ax + b| \;\text{op}\; c`$ as a list of intervals, handling $`c \le 0`$, $`a = 0`$, and $`a < 0`$. Test it against brute-force evaluation on a fine grid for many choices of $`(a, b, c)`$ and all four operators.

## Common Mistakes to Avoid

1.  **Not reversing the inequality** when multiplying or dividing by a negative number.

2.  **Squaring an inequality** without checking that both sides are non-negative: $`-3 < 2`$ but $`9 > 4`$.

3.  **Subtracting inequalities:** from $`a < b`$ and $`c < d`$ you may add, but not subtract.

4.  **Forgetting that a strict inequality excludes the boundary line,** in the graph and in the test point $`(1, 3)`$ on $`y < 2x + 1`$.

5.  **Confusing “and” with “or”** in absolute-value inequalities: $`|x| < 2`$ is one interval, $`|x| > 2`$ is two rays.

6.  **Forgetting the special cases:** $`|x| = -3`$ has no solution, $`|x| > -3`$ holds for every $`x`$, and $`|x| = 0`$ has exactly one.

7.  **Writing $`\sqrt{x^2} = x`$** or $`|a + b| = |a| + |b|`$; the correct statements are $`\sqrt{x^2} = |x|`$ and $`|a + b| \le |a| + |b|`$.

8.  **Using only a relative tolerance when comparing with zero.** Add an absolute tolerance.

9.  **Using the mean squared error on data with outliers** without checking the effect of the outliers, or using the mean where the median is the robust summary.

10. **Assuming that every inequality heuristic is a theorem.** Clipping stabilizes learning; it does not make a policy safe.

## Summary

Inequalities describe ranges instead of single values. They are solved like equations except that multiplying or dividing by a negative number reverses them, and several tempting rules (subtracting inequalities, squaring, taking reciprocals) are false without extra conditions. In two variables an inequality is a half-plane, found with a test point and a solid or dashed boundary; a system defines a feasible region, and the maximum of a linear objective over it is reached at a corner. The absolute value is the distance from zero, and $`|x - a|`$ is the distance from $`a`$: $`|x - a| < r`$ is an interval (an “and”), $`|x - a| > r`$ is two rays (an “or”), and the equations and inequalities have special cases when the right side is zero or negative. Three fundamental inequalities hold for all numbers or vectors: the triangle inequality, the Cauchy–Schwarz inequality (which bounds the cosine similarity by $`\pm 1`$), and $`\text{HM} \le \text{GM} \le \text{AM}`$ (which makes the F1 score smaller than the plain average of precision and recall).

In AI, the absolute value defines tolerance and `isclose`, the L1 loss (whose minimizer is the median and which is robust to outliers), the Huber loss, and the L1 penalty whose soft-thresholding solution produces exact zeros; inequality constraints define the margins of support vector machines and the clipping of rewards and gradients; and “$`\pm`$” statements are absolute-value inequalities that define intervals.

The next chapter studies sequences and series, the patterns that arise when we apply an operation repeatedly.

### Key terms

inequality, strict, non-strict, compound inequality, interval; half-plane, boundary line, test point, system of inequalities, feasible region, corner point, linear programming; absolute value, distance, absolute-value equation, absolute-value inequality; triangle inequality, reverse triangle inequality, Cauchy–Schwarz inequality, cosine similarity; arithmetic, geometric, and harmonic mean; tolerance, relative and absolute tolerance, `isclose`; L1 and L2 loss, MAE, MSE, Huber loss, median, mean; regularization, lasso, ridge, soft thresholding, sparsity; margin, clipping, reward clipping, gradient clipping.

## Exercises

1.  Solve $`3x - 5 < 10`$, $`-2x + 7 \ge 1`$, and $`2 < x + 1 \le 5`$, and write the answers in interval notation.

2.  Write as inequalities: “at least $`1000`$”, “no more than $`100`$”, “between $`18`$ and $`65`$ inclusive”, and “within $`0.3`$ of $`9.8`$”.

3.  True or false (give a counterexample or a reason): (a) $`a < b \Rightarrow a^2 < b^2`$; (b) $`0 < a < b \Rightarrow \frac{1}{a} < \frac{1}{b}`$; (c) $`a < b`$ and $`c < d \Rightarrow a + c < b + d`$; (d) $`a < b`$ and $`c < d \Rightarrow a - c < b - d`$.

4.  Which of $`(0,0)`$, $`(1,2)`$, $`(1,3)`$, $`(2,5)`$ satisfy $`y < 2x + 1`$? Which satisfy $`y \le 2x + 1`$?

5.  Do $`(2, 1)`$ and $`(4, 2)`$ satisfy the system $`x + y \le 5`$, $`2x + 3y \le 12`$, $`x \ge 0`$, $`y \ge 0`$?

6.  Maximize $`3a + 4b`$ and then $`5a + b`$ over the region $`a + b \le 5`$, $`2a + 3b \le 12`$, $`a, b \ge 0`$, using its corner points.

7.  Evaluate $`|-7|`$, $`|3 - 8|`$, and $`|x - 3|`$ for $`x = 1`$ and $`x = 6`$. Write $`|x - 3|`$ as a piecewise function.

8.  Solve $`|x - 5| = 2`$, $`|2x + 1| = 7`$, $`|3x - 6| = 0`$, and $`|x + 3| = -2`$.

9.  Solve and write in interval notation: $`|x - 2| < 3`$, $`|x| \ge 2`$, $`|2x - 1| \le 5`$, $`|x + 4| > 1`$.

10. What are the solutions of $`|x| < -1`$, $`|x| > -1`$, $`|x - 3| \le 0`$, and $`|x| > 0`$?

11. Solve $`|x - 3| = |2x + 1|`$ and check both solutions.

12. A sensor reading is $`9.8`$ with tolerance $`0.3`$. Write the set of acceptable true values as an absolute-value inequality and as an interval. Is $`10.2`$ acceptable?

13. An accuracy estimate is $`0.82`$ with margin $`0.03`$. Give the interval, and say whether $`0.80`$ and $`0.86`$ lie in it.

14. Check the triangle inequality for $`a = -3`$, $`b = 5`$, and the reverse triangle inequality. For which $`a`$, $`b`$ is $`|a + b| = |a| + |b|`$?

15. Verify the Cauchy–Schwarz inequality for $`\mathbf{a} = (1, 2)`$, $`\mathbf{b} = (3, 4)`$, and show that equality holds for $`\mathbf{a} = (1, 2)`$ and $`\mathbf{b} = (2, 4)`$.

16. Prove, with the identity of Section 9.5, that $`|a_1 b_1 + a_2 b_2| \le \sqrt{a_1^2 + a_2^2}\sqrt{b_1^2 + b_2^2}`$.

17. Compute HM, GM, and AM of $`2`$ and $`8`$. Compute F1 (HM), GM, and AM for precision $`0.9`$ and recall $`0.5`$.

18. For the errors $`1, -1, 2, -2, 10`$ compute the MAE, the MSE, and the mean Huber loss with $`\delta = 1`$.

19. For the data $`1, 2, 3, 4, 100`$ compute the mean and median. Which of them minimizes $`\sum |x_i - c|`$? Compute the sum at $`c = 3`$ and $`c = 22`$.

20. Compute the Huber loss for $`e = 0.5`$ and $`e = 3`$ with $`\delta = 1`$, and for $`e = 3`$ with $`\delta = 2`$.

21. Apply soft thresholding with $`\lambda = 1`$ to $`z = 3, 0.5, -2.5, 1`$, and ridge shrinkage $`\frac{z}{1 + \lambda}`$ to the same values.

22. Explain in words why the lasso produces exact zeros but ridge regression does not.

23. For $`\mathbf{w} = (2, 2)`$ and $`b = -6`$, compute $`y(\mathbf{w}\cdot\mathbf{x} + b)`$ for $`((3, 2), +1)`$ and $`((2, 1), -1)`$, and the margin width $`\frac{2}{\|\mathbf{w}\|}`$.

24. Clip the rewards $`-5, -0.3, 0.8, 12`$ to $`[-1, 1]`$. Clip the gradient $`(6, 8)`$ to a maximum norm of $`2`$.

25. A training loss over five epochs is $`0.50`$, $`0.30`$, $`0.2001`$, $`0.2000`$, $`0.19995`$. With tolerance $`10^{-3}`$ and patience $`2`$, after which epoch does early stopping trigger?

26. Compute the cosine similarity of $`(1, 2)`$ with $`(2, -1)`$ and with $`(-2, -4)`$. Why must it lie in $`[-1, 1]`$?

27. Describe $`y = -2|x + 1| + 3`$ as a transformation of $`|x|`$, give its vertex, and find where it crosses the $`x`$-axis.

28. **Challenge.** Prove the triangle inequality $`|a + b| \le |a| + |b|`$ from $`-|a| \le a \le |a|`$ and $`-|b| \le b \le |b|`$, and deduce the reverse triangle inequality $`\bigl||a| - |b|\bigr| \le |a - b|`$.

### Answers to exercises

1.  $`x < 5`$: $`(-\infty, 5)`$. $`-2x \ge -6`$, so $`x \le 3`$: $`(-\infty, 3]`$. $`1 < x \le 4`$: $`(1, 4]`$.

2.  $`s \ge 1000`$; $`v \le 100`$; $`18 \le a \le 65`$; $`|x - 9.8| \le 0.3`$.

3.  \(a\) False: $`-3 < 2`$ but $`9 > 4`$. (b) False: the reciprocals reverse, $`\frac{1}{a} > \frac{1}{b}`$. (c) True: add the inequalities. (d) False: $`1 < 2`$ and $`3 < 10`$, but $`-2 > -8`$.

4.  $`y < 2x + 1`$: $`(0,0)`$ yes ($`0 < 1`$); $`(1,2)`$ yes ($`2 < 3`$); $`(1,3)`$ no ($`3 < 3`$ is false); $`(2,5)`$ no ($`5 < 5`$ is false). For $`y \le 2x + 1`$ the points $`(1,3)`$ and $`(2,5)`$ are also solutions, so $`(0,0)`$, $`(1,2)`$, $`(1,3)`$, $`(2,5)`$ all satisfy it.

5.  $`(2, 1)`$: $`3 \le 5`$, $`7 \le 12`$, and both coordinates are non-negative: yes. $`(4, 2)`$: $`6 > 5`$: no.

6.  The corners are $`(0,0), (5,0), (3,2), (0,4)`$. For $`3a + 4b`$ the values are $`0, 15, 17, 16`$: maximum $`17`$ at $`(3, 2)`$. For $`5a + b`$ they are $`0, 25, 17, 4`$: maximum $`25`$ at $`(5, 0)`$.

7.  $`7`$; $`5`$; $`|1 - 3| = 2`$ and $`|6 - 3| = 3`$. $`|x - 3| = x - 3`$ for $`x \ge 3`$ and $`3 - x`$ for $`x < 3`$.

8.  $`x = 3`$ or $`7`$; $`x = 3`$ or $`-4`$; $`x = 2`$; no solution.

9.  $`(-1, 5)`$; $`(-\infty, -2] \cup [2, \infty)`$; $`-5 \le 2x - 1 \le 5`$ gives $`[-2, 3]`$; $`x > -3`$ or $`x < -5`$ gives $`(-\infty, -5) \cup (-3, \infty)`$.

10. No solution; all real numbers; the single solution $`x = 3`$; all $`x \ne 0`$.

11. $`x - 3 = 2x + 1`$ gives $`x = -4`$ ($`|-7| = |-7|`$). $`x - 3 = -(2x + 1)`$ gives $`3x = 2`$, $`x = \frac{2}{3}`$ ($`\left|-\frac{7}{3}\right| = \left|\frac{7}{3}\right|`$).

12. $`|x - 9.8| \le 0.3`$, that is $`[9.5, 10.1]`$. $`10.2`$ is not acceptable.

13. $`[0.79, 0.85]`$. $`0.80`$ is in it; $`0.86`$ is not.

14. $`|a + b| = 2 \le 8 = |a| + |b|`$. Reverse: $`\bigl||a| - |b|\bigr| = 2 \le |a - b| = 8`$. Equality $`|a + b| = |a| + |b|`$ holds when $`a`$ and $`b`$ have the same sign (or one is zero).

15. $`\mathbf{a}\cdot\mathbf{b} = 11 \le \sqrt{5}\sqrt{25} = 5\sqrt{5} \approx 11.18`$. For $`\mathbf{b} = (2, 4)`$: $`\mathbf{a}\cdot\mathbf{b} = 10`$ and $`\|\mathbf{a}\|\|\mathbf{b}\| = \sqrt{5}\sqrt{20} = 10`$: equality, since the vectors are parallel.

16. Expanding, $`(a_1^2 + a_2^2)(b_1^2 + b_2^2) = a_1^2 b_1^2 + a_1^2 b_2^2 + a_2^2 b_1^2 + a_2^2 b_2^2`$ and $`(a_1 b_1 + a_2 b_2)^2 + (a_1 b_2 - a_2 b_1)^2 = a_1^2 b_1^2 + 2a_1 a_2 b_1 b_2 + a_2^2 b_2^2 + a_1^2 b_2^2 - 2a_1 a_2 b_1 b_2 + a_2^2 b_1^2`$; the cross terms cancel, so the two sides are equal. Since $`(a_1 b_2 - a_2 b_1)^2 \ge 0`$, we get $`(a_1 b_1 + a_2 b_2)^2 \le (a_1^2 + a_2^2)(b_1^2 + b_2^2)`$; take square roots.

17. For $`2`$ and $`8`$: HM $`= \frac{2 \cdot 16}{10} = 3.2`$, GM $`= 4`$, AM $`= 5`$. For $`P = 0.9`$, $`R = 0.5`$: HM $`= \frac{2 \cdot 0.45}{1.4} \approx 0.643`$, GM $`= \sqrt{0.45} \approx 0.671`$, AM $`= 0.7`$.

18. MAE $`= \frac{1 + 1 + 2 + 2 + 10}{5} = 3.2`$. MSE $`= \frac{1 + 1 + 4 + 4 + 100}{5} = 22`$. Huber ($`\delta = 1`$): $`0.5, 0.5, 1.5, 1.5, 9.5`$, mean $`= \frac{13.5}{5} = 2.7`$.

19. Mean $`22`$, median $`3`$. The median minimizes $`\sum|x_i - c|`$: the sum is $`2 + 1 + 0 + 1 + 97 = 101`$ at $`c = 3`$ and $`21 + 20 + 19 + 18 + 78 = 156`$ at $`c = 22`$.

20. $`\delta = 1`$: $`e = 0.5`$ gives $`0.125`$; $`e = 3`$ gives $`1 \cdot (3 - 0.5) = 2.5`$. $`\delta = 2`$, $`e = 3`$: $`2 \cdot (3 - 1) = 4`$.

21. Lasso: $`2, 0, -1.5, 0`$. Ridge: $`1.5, 0.25, -1.25, 0.5`$.

22. The L1 penalty $`\lambda|w|`$ has a corner at $`w = 0`$: moving away from zero costs $`\lambda`$ per unit immediately, while the quadratic data term gains only $`|z|`$ per unit at first. If $`|z| \le \lambda`$ the loss is therefore smallest exactly at $`0`$. The L2 penalty $`\frac{\lambda}{2}w^2`$ is flat near $`0`$ (its slope is zero there), so any nonzero $`z`$ pulls the minimizer slightly away from zero, and it only shrinks proportionally.

23. $`(3,2)`$, $`+1`$: $`2 \cdot 3 + 2 \cdot 2 - 6 = 4 \ge 1`$. $`(2,1)`$, $`-1`$: $`-1 \cdot (4 + 2 - 6) = 0 < 1`$, which violates the constraint. Margin width $`\frac{2}{\sqrt{8}} \approx 0.707`$.

24. $`-1, -0.3, 0.8, 1`$. The gradient $`(6, 8)`$ has norm $`10`$, so it is scaled by $`\frac{2}{10}`$: $`(1.2, 1.6)`$.

25. The changes are $`0.2`$, $`0.0999`$, $`0.0001`$, $`0.00005`$. After epoch $`5`$ the last two changes are both below $`10^{-3}`$, so it stops after epoch $`5`$.

26. $`\frac{(1)(2) + (2)(-1)}{\sqrt{5}\sqrt{5}} = 0`$ and $`\frac{-2 - 8}{\sqrt{5}\sqrt{20}} = -1`$. By Cauchy–Schwarz, $`|\mathbf{a}\cdot\mathbf{b}| \le \|\mathbf{a}\|\|\mathbf{b}\|`$, so the quotient has absolute value at most $`1`$.

27. From $`|x|`$: shift left $`1`$, stretch vertically by $`2`$, reflect in the $`x`$-axis, shift up $`3`$. Vertex $`(-1, 3)`$, an upside-down V. Roots: $`|x + 1| = 1.5`$, so $`x = 0.5`$ or $`x = -2.5`$.

28. Adding $`-|a| \le a \le |a|`$ and $`-|b| \le b \le |b|`$ gives $`-(|a| + |b|) \le a + b \le |a| + |b|`$, which means $`|a + b| \le |a| + |b|`$. For the reverse form write $`|a| = |(a - b) + b| \le |a - b| + |b|`$, so $`|a| - |b| \le |a - b|`$. Exchanging $`a`$ and $`b`$ gives $`|b| - |a| \le |a - b|`$. Both together say $`\bigl||a| - |b|\bigr| \le |a - b|`$.

## References

- Stewart, J. (2015). *Precalculus: Mathematics for Calculus*. Cengage Learning.

- Larson, R., and Hostetler, R. P. (2013). *Precalculus with Limits*. Cengage Learning.

- Anton, H., Bivens, I., and Davis, S. (2013). *Calculus: Early Transcendentals*. Wiley.

- Tibshirani, R. (1996). Regression shrinkage and selection via the lasso. *Journal of the Royal Statistical Society, Series B*, 58(1), 267–288.

- Huber, P. J. (1964). Robust estimation of a location parameter. *The Annals of Mathematical Statistics*, 35(1), 73–101.

- Cortes, C., and Vapnik, V. (1995). Support-vector networks. *Machine Learning*, 20, 273–297.

- Hastie, T., Tibshirani, R., and Friedman, J. (2009). *The Elements of Statistical Learning*. Springer.

- Harris, C. R., et al. (2020). Array programming with NumPy. *Nature*, 585, 357–362.

# Sequences and Series

## Introduction

Chapter 9 ended with the idea of *closeness*: a value is within a tolerance of its target when $`|x - a| < \varepsilon`$. This chapter applies that idea to *lists of numbers that go on forever*. A **sequence** is an ordered list of numbers, such as $`1, 2, 3, 4, \ldots`$ or $`1, \frac{1}{2}, \frac{1}{4}, \frac{1}{8}, \ldots`$, and a **series** is the sum of the terms of a sequence. Sequences describe what happens step by step: the balance of a savings account month after month, the loss of a model epoch after epoch, the position of a word in a sentence. Series describe what accumulates: total savings, total reward, total error.

In natural language processing a sentence is a sequence of words, each of which depends on the words before it. In finance the monthly payments of a loan form a sequence whose sum and trend can be analyzed and forecast. In reinforcement learning an agent receives a sequence of rewards and cares about their (discounted) sum. These examples show how sequences are embedded in real data streams. Understanding them improves our mathematical thinking and lays the groundwork for the models that process data *in order*: recurrent neural networks, transformers, and the time-series models used to predict temperatures, demand, or stock prices.

### Why start here?

Sequence reasoning goes wrong in quiet ways. Counting from $`0`$ in Python and from $`1`$ in a formula produces off-by-one errors that change every answer. A series whose terms shrink to zero can still grow without limit: the harmonic series $`1 + \frac{1}{2} + \frac{1}{3} + \cdots`$ passes $`14`$ after a million terms and never stops. The decimal $`0.999\ldots`$ is not “almost” $`1`$: it *equals* $`1`$. A learning rate must get smaller as training goes on, but if it shrinks too fast the model cannot reach its optimum, and if it shrinks too slowly the noise never averages out. A discount factor of $`\gamma = 0.99`$ instead of $`0.9`$ changes how far ahead an agent looks by a factor of ten. Each of these is a question about sums of sequences, and the answers are in this chapter.

### What you will learn

By the end of this chapter you should be able to:

- define a sequence by an explicit formula or a recursive rule, use sigma notation, and say what it means for a sequence to converge to a limit using the inequality $`|a_n - L| < \varepsilon`$ of Chapter 9;

- recognize arithmetic and geometric sequences, find their $`n`$th terms, and sum them with the closed formulas, including the special case $`r = 1`$;

- apply these sums to savings, compound interest, depreciation, and loan payments;

- define a partial sum, decide whether an infinite series converges, find the exact sum of a geometric series, and use the divergence, comparison, ratio, and alternating-series ideas;

- explain why the harmonic series diverges while $`\sum 1/n^2`$ converges, and why $`0.999\ldots = 1`$;

- use sequences and series in AI: discounted returns, learning-rate schedules and the Robbins–Monro conditions, gradient descent on a quadratic, exponential moving averages, positional encodings, and moving averages and differences of data;

- implement all of these in Python and check formulas by brute force.

### How to read this chapter

The conventions are as before: blue boxes for definitions, gray for examples, green for AI connections, red for pitfalls. The chapter contains its own **code lab** (Section 10.7) with scripts and a notebook in the companion repository, and ends with exercises with answers. The word “sequence” is used for the list and “series” for its sum throughout; the two are different objects, and confusing them is the most common mistake of the chapter.

## Sequences

### What is a sequence?

> **Definition: Sequence**
>
> A **sequence** is an ordered list of numbers $`a_1, a_2, a_3, \ldots`$, one for each positive integer $`n`$. The number $`a_n`$ is the **$`n`$th term**, and $`n`$ is its **index**. We write the whole sequence as $`(a_n)`$ or $`\{a_n\}_{n \ge 1}`$. A sequence is **finite** if it stops at some $`a_N`$ and **infinite** otherwise.

Here are some sequences, with what they do:

- $`1, 2, 3, 4, \ldots`$ with $`a_n = n`$ grows without bound.

- $`1, \frac{1}{2}, \frac{1}{3}, \frac{1}{4}, \ldots`$ with $`a_n = \frac{1}{n}`$ shrinks toward $`0`$ but never reaches it.

- $`1, -1, 1, -1, \ldots`$ with $`a_n = (-1)^{n+1}`$ jumps between two values forever.

- $`2, 3, 5, 7, 11, \ldots`$, the prime numbers, is a perfectly good sequence even though no simple formula gives $`a_n`$.

A sequence is a function whose inputs are the positive integers, so its graph is a set of *separate points* $`(n, a_n)`$, not a curve. Mathematics usually starts the index at $`1`$ while Python starts at $`0`$: the first term is `a[0]`, the $`n`$th is `a[n - 1]`. Most off-by-one errors with sequences come from mixing the two conventions.

### Explicit and recursive definitions

A sequence can be given in two ways. An **explicit formula** gives $`a_n`$ directly from $`n`$: for $`a_n = 3 + 2(n - 1)`$ the terms are $`3, 5, 7, 9, \ldots`$ and the hundredth term is $`a_{100} = 3 + 2 \cdot 99 = 201`$ without computing the 99 before it. A **recursive definition** gives the first term (or first few) and a rule for the next term in terms of the previous ones: $`a_1 = 3`$ and $`a_{n+1} = a_n + 2`$ produces the same list one term at a time. The recursive form is often the natural description of a process (“each month add the interest”), and the explicit form is the one we can evaluate quickly and analyze. Much of this chapter finds the explicit formula hiding behind a recursive rule.

The most famous recursive sequence is the **Fibonacci sequence**: $`F_1 = F_2 = 1`$ and $`F_{n+2} = F_{n+1} + F_n`$, which gives
``` math
1, \ 1, \ 2, \ 3, \ 5, \ 8, \ 13, \ 21, \ 34, \ 55, \ \ldots
```
Each term is the sum of the two before it. The ratios of consecutive terms,
``` math
\frac{F_{n+1}}{F_n} = 1,\ 2,\ 1.5,\ 1.667,\ 1.6,\ 1.625, \ldots,
```
settle down to the golden ratio $`\varphi = \frac{1 + \sqrt{5}}{2} \approx 1.618034`$, an example of a *limit*.

> **AI Connection: A recurrent network is a recursive sequence**
>
> A recurrent neural network processes an input sequence $`x_1, x_2, \ldots, x_T`$ and keeps a hidden state $`h_t = f(h_{t-1}, x_t)`$ that is updated at every step. The sequence of states $`(h_t)`$ is defined *recursively*: each state depends on the previous one and the current input. This is why such a network must be run step by step, and why information from early inputs can fade or blow up as it passes through many steps. The fading and the blowing up are exactly what happens to $`r^n`$ when $`|r| < 1`$ or $`|r| > 1`$, as we will see in Sections 10.4 and 10.6. Transformers avoid the step-by-step dependence by looking at all positions at once, but they still need to be told where each word is in the sequence (Section 10.6).

### Increasing, bounded, and convergent sequences

We describe the long-term behavior of a sequence with a few words. A sequence is **increasing** if $`a_{n+1} \ge a_n`$ for all $`n`$ and **decreasing** if $`a_{n+1} \le a_n`$; it is **monotone** if it is one or the other. It is **bounded** if there is a number $`M`$ with $`|a_n| \le M`$ for every $`n`$, an absolute-value inequality as in Chapter 9. The sequence $`\frac{1}{n}`$ is decreasing and bounded by $`1`$; the sequence $`n`$ is increasing and not bounded; the sequence $`(-1)^{n+1}`$ is bounded by $`1`$ but not monotone.

> **Definition: Limit of a sequence**
>
> A sequence $`(a_n)`$ **converges** to the number $`L`$, written $`a_n \to L`$ or $`\lim_{n \to \infty} a_n = L`$, if for every tolerance $`\varepsilon > 0`$ there is an index $`N`$ such that
> ``` math
> |a_n - L| < \varepsilon \qquad \text{for all } n > N.
> ```
> A sequence that does not converge to any number **diverges**.

The definition says that the terms eventually stay within *any* chosen distance of $`L`$: for every tolerance, from some point on, every term is “close”. It is the language of Chapter 9 applied to an infinite list. Take $`a_n = \frac{1}{n}`$ and $`L = 0`$. We need $`|\frac{1}{n} - 0| < \varepsilon`$, that is $`n > \frac{1}{\varepsilon}`$. For $`\varepsilon = 0.001`$ every term from $`n = 1001`$ on is within the tolerance, and no smaller $`\varepsilon`$ is a problem: take $`N`$ larger. So $`\frac{1}{n} \to 0`$.

> **Example: A limit with a tolerance**
>
> Show that $`a_n = \frac{3n + 1}{n + 2} \to 3`$ and find an index $`N`$ for $`\varepsilon = 0.5`$ and for $`\varepsilon = 0.01`$.\
> The distance to the limit is $`|a_n - 3| = \left|\frac{3n + 1 - 3n - 6}{n + 2}\right| = \frac{5}{n + 2}`$, which gets smaller as $`n`$ grows. The inequality $`\frac{5}{n + 2} < \varepsilon`$ holds when $`n + 2 > \frac{5}{\varepsilon}`$. For $`\varepsilon = 0.5`$ this means $`n + 2 > 10`$, so $`n \ge 9`$ (indeed $`a_9 = \frac{28}{11} \approx 2.545`$ is within $`0.5`$ of $`3`$, while $`a_8 = 2.5`$ is exactly $`0.5`$ away). For $`\varepsilon = 0.01`$ it means $`n + 2 > 500`$, so $`n \ge 499`$. Figure <a href="#fig:limit" data-reference-type="ref" data-reference="fig:limit">10.1</a> shows the first twenty terms entering the band around $`3`$.

<figure id="fig:limit" data-latex-placement="H">
<p>*[Figure omitted in the Markdown version; see the PDF.]*</p>
<figcaption>The terms of <span class="math inline">$a_n = \frac{3n+1}{n+2}$</span> approach <span class="math inline"><em>L</em> = 3</span>. For the tolerance <span class="math inline"><em>ε</em> = 0.5</span> the shaded band is <span class="math inline">2.5 &lt; <em>y</em> &lt; 3.5</span>, and all terms from <span class="math inline"><em>n</em> = 9</span> on lie inside it.</figcaption>
</figure>

Not every sequence has a limit. The sequence $`(-1)^{n+1}`$ visits $`1`$ and $`-1`$ forever, and $`a_n = n`$ leaves every bounded range, so both diverge. Four facts are used constantly:

- If $`a_n \to L`$ and $`b_n \to M`$, then $`a_n + b_n \to L + M`$, $`a_n b_n \to LM`$, and $`\frac{a_n}{b_n} \to \frac{L}{M}`$ when $`M \ne 0`$.

- A convergent sequence is bounded, and a sequence that is increasing and bounded above (or decreasing and bounded below) converges.

- $`\frac{1}{n^p} \to 0`$ for every $`p > 0`$.

- $`r^n \to 0`$ if $`|r| < 1`$, $`r^n \to 1`$ if $`r = 1`$, and $`r^n`$ diverges if $`|r| > 1`$ or $`r = -1`$.

The last fact is the engine of the chapter. For $`r = 0.9`$ the powers are $`0.9,\ 0.81,\ 0.729, \ldots`$ and fall below $`10^{-6}`$ after $`132`$ steps; for $`r = 1.1`$ they grow past any bound; for $`r = -0.9`$ they shrink while alternating in sign.

### Sigma notation

> **Definition: Sigma notation**
>
> The sum of the terms $`a_m, a_{m+1}, \ldots, a_n`$ is written
> ``` math
> \sum_{k=m}^{n} a_k = a_m + a_{m+1} + \cdots + a_n .
> ```
> The letter $`k`$ is the **index of summation**; it is a dummy variable, and $`\sum_{k=1}^{n} a_k`$ and $`\sum_{j=1}^{n} a_j`$ mean the same thing. The sum of the first $`n`$ terms of a sequence, $`S_n = a_1 + \cdots + a_n`$, is called its **$`n`$th partial sum**, and a sum of the terms of a sequence is called a **series**.

For example $`\sum_{k=1}^{5}(2k + 1) = 3 + 5 + 7 + 9 + 11 = 35`$. Sums obey simple algebraic rules: they are *linear*,
``` math
\sum_{k=1}^{n}(c\,a_k + b_k) = c\sum_{k=1}^{n} a_k + \sum_{k=1}^{n} b_k, \qquad \sum_{k=1}^{n} c = nc,
```
so the example above is $`2 \cdot 15 + 5 = 35`$ using $`\sum k = 15`$. Three sums of powers are worth knowing:
``` math
\sum_{k=1}^{n} k = \frac{n(n+1)}{2}, \qquad \sum_{k=1}^{n} k^2 = \frac{n(n+1)(2n+1)}{6}, \qquad \sum_{k=1}^{n} k^3 = \left(\frac{n(n+1)}{2}\right)^{2}.
```
For $`n = 10`$ they give $`55`$, $`385`$, and $`3025`$. The first of them is the subject of the next section.

## Arithmetic Sequences

### Constant differences

> **Definition: Arithmetic sequence**
>
> A sequence is **arithmetic** if the difference between consecutive terms is constant. This number is the **common difference** $`d`$, so $`a_{n+1} = a_n + d`$, and the $`n`$th term is
> ``` math
> a_n = a_1 + (n - 1)d.
> ```

The formula says that to reach term $`n`$ from term $`1`$ we take $`n - 1`$ steps of size $`d`$ (not $`n`$ steps: this is the off-by-one error to watch for). The sequence $`5, 8, 11, 14, \ldots`$ has $`d = 3`$ and $`a_{20} = 5 + 19 \cdot 3 = 62`$. If we know two terms we can find $`d`$ and $`a_1`$: from $`a_3 = 11`$ and $`a_7 = 23`$, four steps of size $`d`$ lead from $`a_3`$ to $`a_7`$, so $`d = \frac{23 - 11}{4} = 3`$ and $`a_1 = a_3 - 2d = 5`$. Because $`a_n = dn + (a_1 - d)`$ is a linear function of $`n`$ (Chapter 5), an arithmetic sequence is a set of points on a straight line of slope $`d`$; it is increasing for $`d > 0`$, decreasing for $`d < 0`$, and constant for $`d = 0`$.

Suppose a person saves $`\$100`$ every month. The total saved after each month forms an arithmetic sequence $`100, 200, 300, \ldots`$ with $`a_1 = 100`$ and $`d = 100`$, and after $`n`$ months the total is $`a_n = 100n`$. Another example is a manufacturing cost that rises by $`\$50`$ for each additional item because of rising material costs, which gives a constant difference of $`50`$. In machine learning, a learning rate that increases by a constant amount at each step during a warm-up phase is an arithmetic sequence (Section 10.6).

### The sum of an arithmetic sequence

The partial sum of an arithmetic sequence has a famous derivation, said to come from the schoolboy Gauss, who was asked to add the numbers from $`1`$ to $`100`$. Write the sum twice, once forward and once backward:
``` math
\begin{align*}
S_n &= a_1 + (a_1 + d) + \cdots + (a_1 + (n-1)d),\\
S_n &= a_n + (a_n - d) + \cdots + (a_n - (n-1)d).
\end{align*}
```
Adding the two lines term by term, every pair has the same sum $`a_1 + a_n`$, and there are $`n`$ pairs, so $`2S_n = n(a_1 + a_n)`$. Using $`a_n = a_1 + (n-1)d`$,
``` math
S_n = \frac{n}{2}\bigl(2a_1 + (n - 1)d\bigr) = \frac{n(a_1 + a_n)}{2}.
```
The second form says: *the sum is the number of terms times the average of the first and last*. For Gauss’s problem $`a_1 = 1`$, $`a_{100} = 100`$, so $`S_{100} = \frac{100 \cdot 101}{2} = 5050`$, that is $`50`$ pairs $`1 + 100 = 2 + 99 = \cdots = 101`$.

> **Example: Three arithmetic sums**
>
> \(a\) **Tasks.** A batch has $`20`$ tasks. The first takes $`2`$ minutes and each one takes $`0.5`$ minutes longer than the previous. The last takes $`a_{20} = 2 + 19 \cdot 0.5 = 11.5`$ minutes, and the total time is $`S_{20} = \frac{20}{2}(2 + 11.5) = 135`$ minutes.\
> (b) **Increasing savings.** Deposits of $`100, 110, 120, \ldots`$ for $`12`$ months. The last deposit is $`a_{12} = 100 + 11 \cdot 10 = 210`$, and the total saved is $`S_{12} = \frac{12}{2}(100 + 210) = 1860`$. (Compare the fixed deposit of $`100`$ a month, where the *total saved* is itself the arithmetic sequence $`a_n = 100n`$, and the sum $`S_n`$ of those totals is something else.)\
> (c) **Odd numbers.** The first $`n`$ odd numbers have $`a_1 = 1`$, $`d = 2`$, so $`1 + 3 + 5 + \cdots + (2n - 1) = \frac{n}{2}\bigl(2 + 2(n-1)\bigr) = n^2`$. For $`n = 5`$: $`1 + 3 + 5 + 7 + 9 = 25`$.

> **AI Connection: Counting pairs: why attention is quadratic**
>
> How many pairs of words can be compared in a sentence of $`n`$ words? The first word pairs with the $`n - 1`$ others, the second with the $`n - 2`$ remaining, and so on, so the number of pairs is $`(n - 1) + (n - 2) + \cdots + 1 = \frac{n(n - 1)}{2}`$, an arithmetic series. For $`n = 1000`$ tokens that is $`499{,}500`$ pairs. The cost of the self-attention layer of a transformer grows with the number of pairs, so doubling the length of the input multiplies it by about *four*, not two. This quadratic growth is the reason long inputs are expensive, and the reason much research tries to reduce it.

## Geometric Sequences

### Constant ratios

> **Definition: Geometric sequence**
>
> A sequence is **geometric** if each term is the previous one multiplied by a constant, the **common ratio** $`r`$, so $`a_{n+1} = r\,a_n`$, and the $`n`$th term is
> ``` math
> a_n = a_1\, r^{\,n-1}.
> ```

The behavior depends on $`r`$. For $`r > 1`$ and $`a_1 > 0`$ the terms grow without bound; for $`0 < r < 1`$ they decrease toward $`0`$; for $`r < 0`$ they alternate in sign; for $`r = 1`$ they are constant; and for $`r = -1`$ they alternate between $`a_1`$ and $`-a_1`$. Some examples:

- $`2, 6, 18, 54, \ldots`$ has $`r = 3`$; $`3, -6, 12, -24, \ldots`$ has $`r = -2`$; $`80, 40, 20, 10, \ldots`$ has $`r = \frac{1}{2}`$.

- **Population.** If a population of $`1000`$ doubles every year, the sizes $`1000, 2000, 4000, \ldots`$ form a geometric sequence with $`r = 2`$, and after $`10`$ years it is $`a_{11} = 1000 \cdot 2^{10} = 1{,}024{,}000`$. The same model describes viral content spread and early exponential improvement in AI systems.

- **Depreciation.** If a car worth $`\$30{,}000`$ loses $`20\%`$ of its value each year, its value is multiplied by $`r = 0.8`$ every year, and after $`5`$ years it is $`30000 \cdot 0.8^5 = \$9830.40`$. In AI hardware planning, the same formula estimates the long-term cost of a cluster of GPUs.

- **Compound interest.** An amount of $`\$1000`$ growing at $`5\%`$ per year is multiplied by $`r = 1.05`$ each year, and after $`10`$ years it is $`1000 \cdot 1.05^{10} \approx \$1628.89`$.

In general, a quantity that changes by a fixed *percentage* per period is geometric with $`r = 1 + \frac{p}{100}`$ ($`p`$ negative for a decrease). The time to double at growth rate $`p`$ per period solves $`(1 + p)^n = 2`$, so $`n = \frac{\ln 2}{\ln(1 + p)}`$; for $`6\%`$ it is $`11.90`$ periods, and the handy “rule of $`72`$” ($`72/6 = 12`$) is a close approximation.

Figure <a href="#fig:arithgeom" data-reference-type="ref" data-reference="fig:arithgeom">10.2</a> contrasts the two kinds of growth: an arithmetic sequence adds the same *amount* at every step and lies on a line, while a geometric sequence multiplies by the same *factor* and curves upward faster and faster.

<figure id="fig:arithgeom" data-latex-placement="H">
<p>*[Figure omitted in the Markdown version; see the PDF.]*</p>
<figcaption>Left: an arithmetic sequence adds a constant (<span class="math inline"><em>d</em> = 2</span>), so its points lie on a line. Right: a geometric sequence multiplies by a constant (<span class="math inline"><em>r</em> = 2</span>), so it grows faster and faster: <span class="math inline">1, 2, 4, …, 128</span>.</figcaption>
</figure>

### The sum of a geometric sequence

Let $`S_n = a_1 + a_1 r + a_1 r^2 + \cdots + a_1 r^{n-1}`$. Multiply by $`r`$ to shift every term one place: $`rS_n = a_1 r + a_1 r^2 + \cdots + a_1 r^{n}`$. Subtracting, almost everything cancels:
``` math
S_n - rS_n = a_1 - a_1 r^{n} \quad\Longrightarrow\quad S_n = a_1\,\frac{1 - r^n}{1 - r}, \qquad r \ne 1.
```
If $`r = 1`$ every term equals $`a_1`$ and the sum is simply $`S_n = n\,a_1`$; the formula above divides by $`1 - r = 0`$ and cannot be used. For $`r > 1`$ it is often written $`S_n = a_1\frac{r^n - 1}{r - 1}`$, which avoids negative numbers.

> **Example: Geometric sums**
>
> \(a\) $`1 + 3 + 9 + 27 + 81`$: $`a_1 = 1`$, $`r = 3`$, $`n = 5`$, so $`S_5 = \frac{1 - 3^5}{1 - 3} = \frac{-242}{-2} = 121`$.\
> (b) **Binary tree.** The levels of a full binary tree hold $`1, 2, 4, \ldots`$ nodes, so a tree of depth $`9`$ (levels $`0`$ to $`9`$) has $`1 + 2 + \cdots + 2^9 = 2^{10} - 1 = 1023`$ nodes, and one of depth $`19`$ has $`2^{20} - 1 = 1{,}048{,}575`$. Adding one level *doubles* the tree.\
> (c) **Saving with interest.** Depositing $`\$100`$ at the end of each month into an account that pays $`0.5\%`$ per month, each deposit grows by the factor $`1.005`$ for every month it stays. After $`12`$ months the deposits are worth $`100\,(1.005^{11} + \cdots + 1.005 + 1) = 100\cdot\frac{1.005^{12} - 1}{0.005} \approx \$1233.56`$, compared with $`\$1200`$ deposited.

### Loans and the geometric series

Loan payments are the classic use of the geometric sum. A loan of $`L`$ at monthly interest rate $`i`$ is repaid by $`n`$ equal monthly payments $`P`$. After each month the balance is multiplied by $`(1 + i)`$ and then reduced by $`P`$: $`B_k = (1 + i)B_{k-1} - P`$ with $`B_0 = L`$. Unrolling the recursion $`n`$ times gives
``` math
B_n = L(1 + i)^n - P\bigl(1 + (1 + i) + \cdots + (1 + i)^{n-1}\bigr) = L(1 + i)^n - P\,\frac{(1 + i)^n - 1}{i}.
```
The loan is repaid when $`B_n = 0`$, which gives the payment formula
``` math
P = \frac{L\,i}{1 - (1 + i)^{-n}}.
```
For $`L = \$10{,}000`$ at $`6\%`$ per year ($`i = 0.005`$ per month) over $`n = 12`$ months, $`P = \frac{10000 \cdot 0.005}{1 - 1.005^{-12}} \approx \$860.66`$, so the total interest is $`12 \cdot 860.66 - 10000 \approx \$327.97`$. The first month’s interest is $`10000 \cdot 0.005 = \$50`$ and the principal repaid is $`860.66 - 50 = \$810.66`$; each month the interest falls and the share of principal rises. The same formula, with different names, gives the monthly payment of a mortgage and the future value of a regular investment plan.

### Arithmetic versus geometric

<div id="tab:arithgeom">

|  | **Arithmetic** | **Geometric** |
|:---|:---|:---|
| Rule | add $`d`$: $`a_{n+1} = a_n + d`$ | multiply by $`r`$: $`a_{n+1} = r\,a_n`$ |
| $`n`$th term | $`a_1 + (n-1)d`$ | $`a_1 r^{\,n-1}`$ |
| Sum of $`n`$ terms | $`\frac{n}{2}\bigl(2a_1 + (n-1)d\bigr)`$ | $`a_1\frac{1 - r^n}{1 - r}`$, or $`n a_1`$ if $`r = 1`$ |
| Growth | linear: constant *amount* | exponential: constant *percentage* |
| Graph | points on a line | points on an exponential curve |
| Example | saving $`\$100`$ a month | compound interest, depreciation |

The two basic kinds of sequence side by side.

</div>

The two are linked by the logarithm: if $`a_n = a_1 r^{n-1}`$ then $`\ln a_n = \ln a_1 + (n - 1)\ln r`$, which is arithmetic with common difference $`\ln r`$. So a geometric sequence becomes a straight line on a logarithmic scale, and the slope of that line measures the growth rate. The differences of an arithmetic sequence are constant, the *ratios* of a geometric sequence are constant, and a sequence such as $`1, 4, 9, 16`$ has neither (its differences $`3, 5, 7`$ are themselves arithmetic).

> **Common Pitfall: $`n`$ or $`n - 1`$?**
>
> The $`n`$th term is $`a_1 + (n - 1)d`$ or $`a_1 r^{\,n-1}`$, with $`n - 1`$, because the first term has had no steps applied to it. Writing $`a_1 + nd`$ gives the *next* term. In the same way, $`1000 \cdot 2^{10}`$ is the population after $`10`$ years, which is the *eleventh* term of the sequence that starts at $`1000`$. Always check the formula on the first term: $`n = 1`$ must give $`a_1`$.

> **AI Connection: Exponential growth and the size of search spaces**
>
> A decision tree or a search tree with branching factor $`b`$ has $`b^k`$ nodes at level $`k`$, a geometric sequence, and $`\frac{b^{d+1} - 1}{b - 1}`$ nodes in total down to depth $`d`$. For $`b = 2`$ and $`d = 9`$ that is the $`1023`$ nodes of the example above, and the cost of exploring the whole tree doubles with each added level. The same count explains why the number of possible text sequences is astronomical: with a vocabulary of $`V = 50{,}000`$ tokens there are $`V^{10} \approx 9.8 \times 10^{46}`$ sequences of just ten tokens. No algorithm can enumerate them, which is why language models learn a *probability* for the next token instead, and why search procedures such as beam search keep only a few candidates at each step.

## Infinite Series and Convergence

### Partial sums

An **infinite series** is the sum of an infinite sequence of terms, $`a_1 + a_2 + a_3 + \cdots = \sum_{k=1}^{\infty} a_k`$. We cannot add infinitely many numbers one by one, so we give the expression a meaning through the *partial sums* $`S_n = a_1 + \cdots + a_n`$, which form a sequence of their own.

> **Definition: Convergent series**
>
> The series $`\sum_{k=1}^{\infty} a_k`$ **converges** to the sum $`S`$ if its sequence of partial sums converges to $`S`$: for every $`\varepsilon > 0`$ there is an $`N`$ with $`|S - S_n| < \varepsilon`$ for all $`n > N`$. Otherwise the series **diverges**. The number $`S - S_n`$, the part that is left out, is the **remainder** or **tail**.

Take the series $`1 + \frac{1}{2} + \frac{1}{4} + \frac{1}{8} + \cdots`$, the distances in Zeno’s paradox: to walk a unit distance you must first walk half, then half of what remains, and so on. The partial sums are $`S_1 = 1`$, $`S_2 = 1.5`$, $`S_3 = 1.75`$, $`S_4 = 1.875`$, $`S_5 = 1.9375`$, and $`S_{10} = 1.998046875`$. They never reach $`2`$ but come as close as we like: $`S - S_n = 2 - S_n = 2^{1-n}`$, which is below $`10^{-6}`$ once $`n \ge 21`$. So the series converges to $`2`$, and the paradox disappears: infinitely many terms can have a finite sum. The tolerance statement $`|S - S_n| < \varepsilon`$ is exactly the absolute-value inequality of Chapter 9, and it is how every numerical algorithm decides when an infinite sum is “good enough”.

### Geometric series

For the geometric sequence $`a_1, a_1 r, a_1 r^2, \ldots`$ the partial sums are $`S_n = a_1\frac{1 - r^n}{1 - r}`$. By the limit facts of Section 10.2, $`r^n \to 0`$ when $`|r| < 1`$, so $`S_n \to \frac{a_1}{1 - r}`$:
``` math
\sum_{k=0}^{\infty} a_1 r^{k} = \frac{a_1}{1 - r}, \qquad |r| < 1.
```
When $`|r| \ge 1`$ the terms do not shrink to zero and the series diverges. The remainder is $`S - S_n = \frac{a_1 r^n}{1 - r}`$, which gives a direct way to count how many terms are needed: the error is below $`\varepsilon`$ when $`\frac{|a_1|\,|r|^n}{|1 - r|} < \varepsilon`$.

> **Example: Repeating decimals are geometric series**
>
> \(a\) $`0.333\ldots = 0.3 + 0.03 + 0.003 + \cdots`$ has $`a_1 = 0.3`$ and $`r = 0.1`$, so the sum is $`\frac{0.3}{0.9} = \frac{1}{3}`$.\
> (b) $`0.999\ldots = \frac{0.9}{1 - 0.1} = 1`$. This is not an approximation: the difference between $`1`$ and the decimal with $`n`$ nines is $`10^{-n}`$, which is below every positive tolerance, so the distance between $`1`$ and $`0.999\ldots`$ is exactly zero.\
> (c) $`0.2727\ldots = \frac{27}{100} + \frac{27}{10000} + \cdots = \frac{0.27}{1 - 0.01} = \frac{27}{99} = \frac{3}{11}`$.\
> (d) $`0.1666\ldots = 0.1 + 0.0666\ldots = \frac{1}{10} + \frac{0.06}{1 - 0.1} = \frac{1}{10} + \frac{1}{15} = \frac{1}{6}`$.\
> (e) An alternating series: $`1 - \frac{1}{2} + \frac{1}{4} - \cdots`$ has $`r = -\frac{1}{2}`$ and sum $`\frac{1}{1 + 1/2} = \frac{2}{3}`$.\
> (f) How many terms of $`0.3 + 0.03 + 0.003 + \cdots`$ give the sum $`\frac{1}{3}`$ to within $`10^{-6}`$? The tail is $`\frac{0.3 \cdot 0.1^n}{0.9} = \frac{0.1^n}{3}`$, which is $`3.3 \times 10^{-6}`$ for $`n = 5`$ and $`3.3 \times 10^{-7}`$ for $`n = 6`$, so six terms are enough.

Figure <a href="#fig:partial" data-reference-type="ref" data-reference="fig:partial">10.3</a> (left) shows the partial sums of $`1 + \frac{1}{2} + \frac{1}{4} + \cdots`$ closing in on $`2`$. The right panel shows the contrasting case of the next subsections.

<figure id="fig:partial" data-latex-placement="H">
<p>*[Figure omitted in the Markdown version; see the PDF.]*</p>
<figcaption>Left: the partial sums of a geometric series with <span class="math inline">|<em>r</em>| &lt; 1</span> approach the sum <span class="math inline">2</span> (dashed). Right: the partial sums <span class="math inline"><em>H</em><sub><em>n</em></sub></span> of the harmonic series keep growing, like <span class="math inline">ln <em>n</em> + 0.5772</span> (curve), and have no limit.</figcaption>
</figure>

### The divergence test

If a series converges, its terms must shrink to zero: $`a_n = S_n - S_{n-1}`$ is the difference of two numbers that both tend to $`S`$, so $`a_n \to 0`$. In contrapositive form this is the **divergence test**: *if $`a_n`$ does not tend to $`0`$, the series diverges.* Thus $`1 + 1 + 1 + \cdots`$, $`\frac{1}{2} + \frac{2}{3} + \frac{3}{4} + \cdots`$ (the terms $`\frac{n}{n+1}`$ tend to $`1`$), and $`1 - 1 + 1 - 1 + \cdots`$ (the partial sums alternate between $`1`$ and $`0`$) all diverge. The test can only prove *divergence*. The converse is false, and the next series is the standard counterexample.

### The harmonic series and $`p`$-series

The **harmonic series** $`1 + \frac{1}{2} + \frac{1}{3} + \frac{1}{4} + \cdots`$ has terms that tend to zero, but it diverges. Group the terms in blocks whose lengths double:
``` math
1 + \frac{1}{2} + \underbrace{\left(\frac{1}{3} + \frac{1}{4}\right)}_{> \frac{1}{4} + \frac{1}{4} = \frac{1}{2}} + \underbrace{\left(\frac{1}{5} + \cdots + \frac{1}{8}\right)}_{> 4 \cdot \frac{1}{8} = \frac{1}{2}} + \underbrace{\left(\frac{1}{9} + \cdots + \frac{1}{16}\right)}_{> 8 \cdot \frac{1}{16} = \frac{1}{2}} + \cdots
```
Each block is larger than $`\frac{1}{2}`$, so the partial sum $`H_{2^k}`$ is at least $`1 + \frac{k}{2}`$, which grows without bound. The divergence is extremely slow: $`H_{10} = 2.929`$, $`H_{1000} = 7.485`$, $`H_{10^6} = 14.393`$, and in general $`H_n \approx \ln n + 0.5772`$. To pass $`10`$ takes $`12{,}367`$ terms, and to pass $`20`$ takes about $`2.7 \times 10^8`$. A computer experiment up to a million terms would show a slowly growing, almost flat curve, and could wrongly suggest convergence. This is why we prove divergence and do not read it off a table.

The behavior of $`\sum \frac{1}{n^p}`$, the **$`p`$-series**, depends sharply on the exponent: it *converges if $`p > 1`$ and diverges if $`p \le 1`$*. The case $`p = 2`$ converges (to $`\frac{\pi^2}{6} \approx 1.6449`$, a fact we will not prove), and a short comparison shows why it is bounded. For $`k \ge 2`$,
``` math
\frac{1}{k^2} < \frac{1}{k(k-1)} = \frac{1}{k-1} - \frac{1}{k},
```
so $`S_n = 1 + \sum_{k=2}^{n}\frac{1}{k^2} < 1 + \left(1 - \frac{1}{n}\right) < 2`$: the partial sums increase and stay below $`2`$, and an increasing bounded sequence converges. The same inequality bounds the tail: $`S - S_N < \frac{1}{N}`$, so $`N = 10^6`$ terms give $`1.644933`$, within $`10^{-6}`$ of the true value. This is the **comparison test**: a series of non-negative terms that is smaller than a convergent series converges, and one that is larger than a divergent series diverges.

### Telescoping series

Sometimes the partial sums collapse. Since $`\frac{1}{k(k+1)} = \frac{1}{k} - \frac{1}{k+1}`$,
``` math
\sum_{k=1}^{n}\frac{1}{k(k+1)} = \left(1 - \frac{1}{2}\right) + \left(\frac{1}{2} - \frac{1}{3}\right) + \cdots + \left(\frac{1}{n} - \frac{1}{n+1}\right) = 1 - \frac{1}{n+1},
```
because every term except the first and the last cancels. The partial sums $`1 - \frac{1}{n+1}`$ increase to $`1`$, so the series converges to $`1`$; for $`n = 10`$ the partial sum is $`\frac{10}{11}`$. The tool for splitting a fraction like this is the partial-fraction decomposition of algebra.

### Alternating series and the ratio test

A series whose terms alternate in sign, $`b_1 - b_2 + b_3 - \cdots`$ with $`b_n > 0`$, converges if the sizes $`b_n`$ decrease to $`0`$ (the **alternating series test**), and the error is smaller than the first omitted term: $`|S - S_n| \le b_{n+1}`$. For $`1 - \frac{1}{2} + \frac{1}{3} - \frac{1}{4} + \cdots`$ the sum is $`\ln 2 \approx 0.6931`$; the partial sum with $`100`$ terms is $`0.6882`$, and the error $`0.0050`$ is below the bound $`\frac{1}{101} \approx 0.0099`$. Notice the contrast with the harmonic series: removing the minus signs makes the series diverge. An alternating series that converges only because of the signs is *conditionally* convergent, and reordering its terms can change its sum, so such series need care.

The **ratio test** compares each term with the next. If $`\rho = \lim_{n \to \infty}\left|\frac{a_{n+1}}{a_n}\right|`$ exists, the series converges when $`\rho < 1`$, diverges when $`\rho > 1`$, and the test says nothing when $`\rho = 1`$. It is the test for series that behave like geometric ones, in particular those with factorials or powers.

<div id="tab:ratio">

| **Series** | **Ratio $`\left|\frac{a_{n+1}}{a_n}\right|`$** | **Limit $`\rho`$** | **Conclusion** |
|:---|:---|:---|:---|
| $`\sum \frac{1}{n!}`$ | $`\frac{1}{n+1}`$ | $`0`$ | converges |
| $`\sum \frac{2^n}{n!}`$ | $`\frac{2}{n+1}`$ | $`0`$ | converges |
| $`\sum \frac{n^2}{2^n}`$ | $`\frac{1}{2}\left(\frac{n+1}{n}\right)^2`$ | $`\frac{1}{2}`$ | converges |
| $`\sum \frac{3^n}{n^2}`$ | $`3\left(\frac{n}{n+1}\right)^2`$ | $`3`$ | diverges |
| $`\sum \frac{1}{n}`$ | $`\frac{n}{n+1}`$ | $`1`$ | test fails (diverges) |
| $`\sum \frac{1}{n^2}`$ | $`\left(\frac{n}{n+1}\right)^2`$ | $`1`$ | test fails (converges) |

The ratio test on six series. When $`\rho = 1`$ the test is inconclusive, as the last two rows show.

</div>

### Series that define functions

An infinite sum can also define a function. The geometric series says $`\frac{1}{1 - x} = 1 + x + x^2 + \cdots`$ for $`|x| < 1`$, and the exponential function is
``` math
e^{x} = \sum_{k=0}^{\infty}\frac{x^k}{k!} = 1 + x + \frac{x^2}{2} + \frac{x^3}{6} + \cdots
```
for every real $`x`$ (the ratio test gives $`\rho = 0`$). For $`x = 1`$ the partial sum with the terms up to $`\frac{1}{5!}`$ is $`2.71667`$, and $`15`$ terms already agree with $`e = 2.718281828459\ldots`$ to within $`10^{-12}`$, because the factorials in the denominator make the terms collapse faster than any geometric series. Calculators and numerical libraries compute $`e^x`$, $`\sin x`$, and $`\cos x`$ in just this way, by adding enough terms of a series for the tolerance they need. Signal processing uses a different series, the Fourier series, which breaks a complicated waveform into an infinite sum of sines and cosines; it is not geometric, but the idea of defining something by an infinite summation is the same.

> **AI Connection: A series is how a computer evaluates a function**
>
> The softmax and sigmoid functions used throughout neural networks both rely on $`e^x`$. A first-order series gives the quick estimate $`\frac{1}{1 + e^{-x}} \approx \frac{1}{2} + \frac{x}{4}`$ for small $`x`$: at $`x = 0.5`$ it gives $`0.625`$, while the true value is $`0.6225`$. Knowing *how many* terms a series needs for a given tolerance is the same remainder estimate as in this section: the error of a convergent series is bounded by its tail.

> **Common Pitfall: Terms that go to zero are not enough**
>
> The divergence test is a test for *divergence only*. A series such as $`\sum \frac{1}{n}`$ has $`a_n \to 0`$ and still diverges, and a series such as $`\sum \frac{1}{n^2}`$ has $`a_n \to 0`$ and converges. To know which, use a comparison, the ratio test, or a direct formula for the partial sums. Likewise, a slowly growing table of partial sums proves nothing: $`H_n`$ looks flat at $`n = 10^6`$.

## Applications in AI

### Discounted return in reinforcement learning

In reinforcement learning an agent receives a reward $`r_t`$ at each time step $`t = 0, 1, 2, \ldots`$. Rewards in the future are worth less than rewards now, so the **discounted return** weights them by powers of a **discount factor** $`\gamma`$ with $`0 < \gamma < 1`$:
``` math
G = r_0 + \gamma r_1 + \gamma^2 r_2 + \cdots = \sum_{t=0}^{\infty}\gamma^t r_t .
```
With the rewards $`1, 0, 0, 5`$ and $`\gamma = 0.9`$ the return is $`1 + 0 + 0 + 5 \cdot 0.9^3 = 4.645`$: the large reward three steps away is worth $`3.645`$ today. If the reward is the same number $`r`$ at every step, the return is a geometric series with sum
``` math
G = \frac{r}{1 - \gamma}.
```
For $`r = 1`$, $`\gamma = 0.9`$ this is $`10`$, and for $`\gamma = 0.99`$ it is $`100`$. The number $`\frac{1}{1 - \gamma}`$ is a rough **effective horizon**: the number of future steps that matter. More precisely, the first $`N`$ rewards of a constant reward carry the share $`1 - \gamma^N`$ of the total, and $`95\%`$ is reached after $`29`$ steps for $`\gamma = 0.9`$ and after $`299`$ steps for $`\gamma = 0.99`$ (Figure <a href="#fig:discount" data-reference-type="ref" data-reference="fig:discount">10.4</a>).

The series also explains *why* $`\gamma < 1`$ is required. If every reward satisfies $`|r_t| \le R`$, the triangle inequality of Chapter 9 gives
``` math
|G| \le \sum_{t=0}^{\infty}\gamma^t |r_t| \le R\sum_{t=0}^{\infty}\gamma^t = \frac{R}{1 - \gamma},
```
so the return is always finite and the learning problem is well defined. For $`\gamma = 1`$ the series can diverge, and “the best long-term strategy” may not exist. Maximizing such sums over sequences of actions is how an agent learns the best long-term strategy.

<figure id="fig:discount" data-latex-placement="H">
<p>*[Figure omitted in the Markdown version; see the PDF.]*</p>
<figcaption>The weights <span class="math inline"><em>γ</em><sup><em>t</em></sup></span> of future rewards form a geometric sequence. A small <span class="math inline"><em>γ</em></span> makes the agent short-sighted; a <span class="math inline"><em>γ</em></span> close to <span class="math inline">1</span> makes it look far ahead, at the price of a larger and noisier return.</figcaption>
</figure>

### Learning-rate schedules

Training adjusts parameters with steps of size $`\eta_t`$, the **learning rate** at step $`t`$, and the sequence $`(\eta_t)`$ is called a **schedule**. Common schedules are sequences from this chapter (Figure <a href="#fig:lr" data-reference-type="ref" data-reference="fig:lr">10.5</a>):

- **Linear warm-up** increases $`\eta_t`$ by a constant amount: for a target $`\eta_{\max} = 0.001`$ reached in $`5`$ steps, $`\eta_t = 0.001\frac{t+1}{5}`$ gives $`0.0002, 0.0004, 0.0006, 0.0008, 0.001`$, an arithmetic sequence with $`d = 0.0002`$.

- **Exponential decay** multiplies by a constant: $`\eta_t = \eta_0\gamma^t`$, a geometric sequence. With $`\eta_0 = 0.1`$ and $`\gamma = 0.9`$ the rate is $`0.0349`$ after $`10`$ steps and $`0.0122`$ after $`20`$.

- **Step decay** multiplies by a factor at fixed intervals, for example halving every $`10`$ epochs: $`\eta_t = 0.1 \cdot 0.5^{\lfloor t/10 \rfloor}`$, which gives $`0.1, 0.05, 0.025, \ldots`$, a geometric sequence that is constant between the steps.

- **Inverse-time decay** uses $`\eta_t = \frac{\eta_0}{1 + t/s}`$, which falls more slowly.

<figure id="fig:lr" data-latex-placement="H">
<p>*[Figure omitted in the Markdown version; see the PDF.]*</p>
<figcaption>Three decaying learning-rate schedules. Exponential decay is a geometric sequence; the step schedule is a geometric sequence that is held constant for ten steps at a time.</figcaption>
</figure>

Series enter through a classical question: which schedules guarantee that stochastic gradient descent finds the optimum? The **Robbins–Monro conditions** ask for
``` math
\sum_{t=1}^{\infty}\eta_t = \infty \qquad\text{and}\qquad \sum_{t=1}^{\infty}\eta_t^2 < \infty .
```
The first condition says the steps must be able to travel arbitrarily far. If the gradients are bounded by $`G`$, the triangle inequality gives $`|w_T - w_0| \le \sum_{t} \eta_t |g_t| \le G\sum_t \eta_t`$, so a schedule with a *finite* total step length can never leave a bounded region, however far the optimum is. The second condition says the steps must shrink fast enough for the noise in the gradients to average out. Table <a href="#tab:rm" data-reference-type="ref" data-reference="tab:rm">10.3</a> tests three schedules with the series of Section 10.5, using a million terms.

<div id="tab:rm">

| **Schedule** | $`\sum\eta_t`$ (to $`10^6`$) | $`\sum\eta_t^2`$ (to $`10^6`$) | **$`\sum\eta_t = \infty`$?** | **$`\sum\eta_t^2 < \infty`$?** |
|:---|:---|:---|:---|:---|
| $`\eta_t = \frac{1}{t}`$ | $`14.39`$ (diverges) | $`1.645`$ (converges) | holds | holds |
| $`\eta_t = \frac{1}{\sqrt{t}}`$ | $`1998.5`$ (diverges) | $`14.39`$ (diverges) | holds | **fails** |
| $`\eta_t = 0.9^{t}`$ | $`9.0`$ (converges) | $`4.26`$ (converges) | **fails** | holds |

The Robbins–Monro conditions. Only $`\eta_t = \frac{1}{t}`$ satisfies both: its sum is the harmonic series (divergent), and the sum of its squares is the $`p`$-series with $`p = 2`$ (convergent).

</div>

The schedule $`\frac{1}{\sqrt{t}}`$ fails because $`\sum \eta_t^2 = \sum \frac{1}{t}`$ is the harmonic series, and the exponential schedule fails because its steps add up to at most $`\frac{0.9}{1 - 0.9} = 9`$ in total. This is a theorem for convex problems; practical training of neural networks runs for a fixed number of steps and uses schedules chosen by experiment, so these conditions are a guide to the *trade-off* (decay slowly enough to keep moving, quickly enough to settle) and not a rule.

### Gradient descent on a quadratic is a geometric sequence

The simplest loss is $`f(w) = \frac{\lambda}{2}w^2`$ with $`\lambda > 0`$, whose gradient is $`\lambda w`$. Gradient descent with a learning rate $`\eta`$ gives
``` math
w_{t+1} = w_t - \eta\lambda w_t = (1 - \eta\lambda)\,w_t, \qquad\text{so}\qquad w_t = (1 - \eta\lambda)^{t} w_0 .
```
This is a geometric sequence with ratio $`r = 1 - \eta\lambda`$, and the facts of Section 10.2 tell us everything: the iterates converge to the minimum $`w = 0`$ if and only if $`|r| < 1`$, which is the absolute-value inequality
``` math
|1 - \eta\lambda| < 1 \iff -1 < 1 - \eta\lambda < 1 \iff 0 < \eta < \frac{2}{\lambda}.
```
A learning rate that is too large *overshoots*: with $`\lambda = 2`$ the threshold is $`\eta = 1`$. Table <a href="#tab:gd" data-reference-type="ref" data-reference="tab:gd">10.4</a> lists five choices, with the iterates $`w_t`$ for $`w_0 = 1`$ and the number of steps for $`|w_t| < 10^{-6}`$, which is the smallest $`t`$ with $`|r|^t < 10^{-6}`$, that is $`t > \frac{\ln 10^{-6}}{\ln |r|}`$.

<div id="tab:gd">

| $`\eta`$ | ratio $`r = 1 - 2\eta`$ | **behavior** | **steps to $`|w_t| < 10^{-6}`$** |
|:---|:---|:---|:---|
| $`0.1`$ | $`0.8`$ | smooth decay | $`62`$ |
| $`0.5`$ | $`0`$ | jumps to the minimum | $`1`$ |
| $`0.9`$ | $`-0.8`$ | oscillates and converges | $`62`$ |
| $`1.0`$ | $`-1`$ | oscillates forever ($`1, -1, 1, \ldots`$) | never |
| $`1.1`$ | $`-1.2`$ | oscillates and **diverges** | never ($`|w_t|`$ grows) |

Gradient descent on $`f(w) = w^2`$ ($`\lambda = 2`$) is a geometric sequence with ratio $`1 - 2\eta`$. It converges exactly when $`0 < \eta < 1`$.

</div>

<figure id="fig:gdr" data-latex-placement="H">
<p>*[Figure omitted in the Markdown version; see the PDF.]*</p>
<figcaption>The iterates <span class="math inline"><em>w</em><sub><em>t</em></sub> = <em>r</em><sup><em>t</em></sup></span> of gradient descent on a quadratic. For <span class="math inline">|<em>r</em>| &lt; 1</span> they converge (smoothly if <span class="math inline"><em>r</em> &gt; 0</span>, with alternating signs if <span class="math inline"><em>r</em> &lt; 0</span>); at <span class="math inline">|<em>r</em>| = 1</span> they neither converge nor grow; for <span class="math inline">|<em>r</em>| &gt; 1</span> they diverge.</figcaption>
</figure>

For a loss with several directions of curvature $`\lambda_1 \le \cdots \le \lambda_m`$ the same argument applies in each direction, so a single learning rate must satisfy $`\eta < \frac{2}{\lambda_m}`$ for the *steepest* direction while the *flattest* direction shrinks only by the factor $`1 - \eta\lambda_1`$ per step, which is close to $`1`$. This is the reason why badly scaled problems train slowly and why adaptive methods exist.

### Momentum and exponential moving averages

An **exponential moving average** (EMA) smooths a noisy sequence $`x_1, x_2, \ldots`$ with a recursion:
``` math
m_t = \beta\,m_{t-1} + (1 - \beta)\,x_t, \qquad m_0 = 0,
```
where $`0 < \beta < 1`$. It is used for momentum in optimizers, for the running statistics of batch normalization, for averaging the weights of a model, and for smoothing a loss curve. Unrolling the recursion gives a series:
``` math
m_t = (1 - \beta)\bigl(x_t + \beta x_{t-1} + \beta^2 x_{t-2} + \cdots + \beta^{t-1}x_1\bigr).
```
The weights $`(1 - \beta)\beta^k`$ of older values form a geometric sequence, and they add up to $`(1 - \beta)\frac{1 - \beta^t}{1 - \beta} = 1 - \beta^t`$. For large $`t`$ this is $`1`$, so $`m_t`$ is a weighted average. For small $`t`$ it is not: starting from $`m_0 = 0`$ pulls the average toward zero. With $`\beta = 0.9`$ and the constant input $`x_t = 1`$ the averages are $`0.1, 0.19, 0.271, 0.3439, 0.4095, \ldots`$ instead of $`1`$. The **bias correction** divides by the weight sum:
``` math
\hat{m}_t = \frac{m_t}{1 - \beta^t},
```
which gives exactly $`1, 1, 1, \ldots`$ for the constant input; this is the correction used in the Adam optimizer. The number $`\frac{1}{1 - \beta}`$ is the effective window: for $`\beta = 0.9`$ the most recent $`10`$ values carry the share $`1 - 0.9^{10} = 0.651`$ of the weight.

> **AI Connection: Why Adam needs a geometric series**
>
> The Adam optimizer keeps two exponential moving averages, of the gradients and of their squares, with typical values $`\beta_1 = 0.9`$ and $`\beta_2 = 0.999`$. At step $`t = 1`$ the second average is only $`(1 - 0.999)g_1^2 = 0.001\,g_1^2`$, one thousandth of the right size, and the division by $`1 - \beta_2^{\,t}`$ restores it. Without the corrections the first update would be proportional to $`\frac{0.1\,g_1}{\sqrt{0.001\,g_1^2}} \approx 3.2`$ instead of $`1`$, more than three times too large. The formula for the sum of a geometric sequence is the whole explanation.

### Positional encodings

A transformer reads all the words of a sentence at once, so it must be told the *position* of each word. The sinusoidal positional encoding assigns to position $`p`$ the numbers $`\sin(p\,\omega_i)`$ and $`\cos(p\,\omega_i)`$ for a list of frequencies
``` math
\omega_i = 10000^{-2i/d}, \qquad i = 0, 1, \ldots, \tfrac{d}{2} - 1,
```
where $`d`$ is the size of the encoding. These frequencies form a **geometric sequence** with ratio $`10000^{-2/d}`$. For $`d = 8`$ they are $`1,\ 0.1,\ 0.01,\ 0.001`$ (ratio $`0.1`$), and the wavelengths $`\frac{2\pi}{\omega_i}`$ are $`6.28,\ 62.8,\ 628,\ 6283`$. The pairs act like the hands of clocks that run at geometrically different speeds, so a position is recorded at every scale from a few words to thousands; the same idea is behind the digits of a number written in a base. Because $`|\sin| \le 1`$ and $`|\cos| \le 1`$, every entry of the encoding is bounded by $`1`$ regardless of the position.

### Sequences in data

Time series are sequences of measurements, and two operations from this chapter are their basic tools. The **difference** $`\Delta a_n = a_{n+1} - a_n`$ and the **cumulative sum** $`S_n = a_1 + \cdots + a_n`$ are inverse operations: the difference of the partial sums recovers the terms, and summing the differences recovers the sequence up to its starting value. Differences remove a trend. An arithmetic sequence has constant differences; the squares $`1, 4, 9, 16, \ldots`$ have differences $`3, 5, 7, \ldots`$ (the odd numbers, so the sum of the first $`n`$ odd numbers is $`n^2`$) and constant *second* differences of $`2`$; and a geometric sequence has differences that are again geometric with the same ratio. Time-series models such as ARIMA apply differencing until the series looks stationary (the “I” stands for “integrated”, the cumulative sum), and then model what remains.

A **moving average** smooths a series by averaging a window of $`k`$ consecutive values. It can be computed from partial sums alone: the sum of the window $`a_{i+1}, \ldots, a_{i+k}`$ is $`S_{i+k} - S_i`$, so the window mean is $`\frac{S_{i+k} - S_i}{k}`$. For $`3, 5, 9, 7, 11`$ and $`k = 3`$ the partial sums are $`0, 3, 8, 17, 24, 35`$ and the averages $`\frac{17 - 0}{3}, \frac{24 - 3}{3}, \frac{35 - 8}{3} = 5.67, 7, 9`$. For an arithmetic sequence the window average equals the middle term. To estimate a *growth rate* from data that grow geometrically, take logarithms: $`\ln a_n`$ is arithmetic, so a straight-line fit to $`\ln a_n`$ has slope $`\ln r`$ and recovers $`r`$. These tools are used in the final lab.

### Putting it together

<div id="tab:concepts10">

| **Concept** | **Mathematical idea** | **Where it appears in AI** |
|:---|:---|:---|
| Arithmetic sequence | $`a_1 + (n-1)d`$, sum $`\frac{n}{2}(a_1 + a_n)`$ | linear warm-up, number of pairs in attention |
| Geometric sequence | $`a_1 r^{n-1}`$, sum $`a_1\frac{1 - r^n}{1 - r}`$ | exponential decay, tree sizes, depreciation |
| Geometric series | $`\frac{a_1}{1 - r}`$ for $`|r| < 1`$ | discounted return, effective horizon |
| Harmonic and $`p`$-series | $`\sum \frac{1}{n^p}`$ converges iff $`p > 1`$ | Robbins–Monro learning-rate conditions |
| Contraction $`|1 - \eta\lambda| < 1`$ | geometric sequence with ratio $`r`$ | stability of gradient descent |
| Exponential average | weights $`(1 - \beta)\beta^k`$ summing to $`1 - \beta^t`$ | momentum, Adam, bias correction |
| Geometric frequencies | $`10000^{-2i/d}`$ | sinusoidal positional encoding |
| Difference and cumulative sum | inverse operations | trends, ARIMA, moving averages |
| Log of a geometric sequence | arithmetic with $`d = \ln r`$ | growth-rate estimation, log-scale plots |

Concepts of Chapter 10 and their roles in AI.

</div>

## Code Lab: Sequences and Series in Python

This lab turns the chapter into running code. You need Python 3.10 or newer and NumPy. The complete scripts (`lab1_sequences.py` to `lab4_sequences_in_data.py`) and a Jupyter notebook are in the companion repository, in the folder `ch10_sequences_and_series/`. Predict each output before you run the code, and when a formula is involved, check it against a brute-force loop: an arithmetic or geometric formula is only trusted once it agrees with a sum computed term by term.

### Lab 1: Sequences, arithmetic and geometric sums

The closed formulas of Sections 10.3 and 10.4, with exact fractions so that no rounding hides an error:

    from fractions import Fraction

    def arithmetic_term(a1, d, n):  return a1 + (n - 1) * d
    def arithmetic_sum(a1, d, n):   return Fraction(n, 2) * (2 * a1 + (n - 1) * d)
    def geometric_term(a1, r, n):   return a1 * r ** (n - 1)
    def geometric_sum(a1, r, n):    return n * a1 if r == 1 else a1 * (1 - r ** n) / (1 - r)

    print(arithmetic_term(5, 3, 20), arithmetic_sum(1, 1, 100))              # 62 5050
    print(arithmetic_sum(2, Fraction(1, 2), 20), arithmetic_sum(100, 10, 12))  # 135 1860
    print(geometric_term(1000, 2, 11), geometric_sum(Fraction(1), 2, 10))    # 1024000 1023
    print(geometric_sum(Fraction(1), 3, 5), geometric_sum(7, 1, 5))          # 121 35

    # a formula is trusted only when it agrees with a loop
    print(arithmetic_sum(100, 10, 12) == sum(arithmetic_term(100, 10, k) for k in range(1, 13)))
    print(geometric_sum(Fraction(1), 2, 10) == sum(geometric_term(1, 2, k) for k in range(1, 11)))
    # True  True

Next, classify a list as arithmetic, geometric, both, or neither, using the constant difference or constant ratio:

    def classify(seq):
        s = [Fraction(x) for x in seq]
        out = {}
        diffs = {b - a for a, b in zip(s, s[1:])}          # a set: one value if constant
        if len(diffs) == 1:
            out["arithmetic"] = diffs.pop()
        if all(x != 0 for x in s):                          # a ratio needs non-zero terms
            ratios = {b / a for a, b in zip(s, s[1:])}
            if len(ratios) == 1:
                out["geometric"] = ratios.pop()
        return out

    for seq in ([2, 5, 8, 11], [3, 6, 12, 24], [1, 4, 9, 16], [5, 5, 5], [8, 4, 2, 1]):
        print(seq, {k: str(v) for k, v in classify(seq).items()})
    # [2, 5, 8, 11] {'arithmetic': '3'}      [3, 6, 12, 24] {'geometric': '2'}
    # [1, 4, 9, 16] {}                       [5, 5, 5] {'arithmetic': '0', 'geometric': '1'}
    # [8, 4, 2, 1] {'geometric': '1/2'}

Recursive sequences and a limit. The Fibonacci ratios settle at the golden ratio, and we use the absolute-value tolerance of Chapter 9 to find *when*:

    import math

    def fibonacci(n):
        a, b = 0, 1
        for _ in range(n):
            a, b = b, a + b
        return a

    print([fibonacci(k) for k in range(1, 11)])    # [1, 1, 2, 3, 5, 8, 13, 21, 34, 55]
    phi = (1 + math.sqrt(5)) / 2
    n = next(k for k in range(1, 100) if abs(fibonacci(k + 1) / fibonacci(k) - phi) < 1e-6)
    print(n, round(phi, 6))                        # 16 1.618034
    print(next(k for k in range(1, 10**6) if abs(1 / k) < 1e-3))   # 1001: |1/n| < 0.001

### Lab 2: Partial sums and convergence

Partial sums, the exact sum of a geometric series, and repeating decimals as fractions:

    import itertools
    from fractions import Fraction

    def partial_sums(terms):
        return list(itertools.accumulate(terms))

    def geometric_series_sum(a1, r):
        if abs(r) >= 1:
            raise ValueError("a geometric series converges only for |r| < 1")
        return Fraction(a1) / (1 - Fraction(r))

    print(geometric_series_sum(1, Fraction(1, 2)))                    # 2
    print(geometric_series_sum(Fraction(3, 10), Fraction(1, 10)))     # 1/3
    print([str(x) for x in partial_sums(Fraction(1, 2) ** k for k in range(5))])
    # ['1', '3/2', '7/4', '15/8', '31/16']

    def repeating_decimal(nonrep, rep):               # the number 0.<nonrep><rep><rep>...
        k, m = len(nonrep), len(rep)
        head = int(nonrep) if nonrep else 0
        return Fraction(int(nonrep + rep) - head, 10 ** k * (10 ** m - 1))

    print(repeating_decimal("", "9"), repeating_decimal("", "27"), repeating_decimal("1", "6"))
    # 1 3/11 1/6          (0.999... = 1, 0.2727... = 3/11, 0.1666... = 1/6)

How many terms are needed for a given tolerance? The tail of a geometric series is $`\frac{a_1 r^n}{1-r}`$, so we solve $`|S - S_n| < \varepsilon`$ with a logarithm and then repair any floating-point error at the boundary with a loop:

    import math

    def terms_needed(a1, r, eps):                     # smallest n with |S - S_n| < eps
        tail = lambda n: abs(a1 * r ** n / (1 - r))
        n = max(1, math.floor(math.log(eps * abs(1 - r) / abs(a1)) / math.log(abs(r))) + 1)
        while tail(n) >= eps:
            n += 1
        while n > 1 and tail(n - 1) < eps:
            n -= 1
        return n

    print(terms_needed(1, 0.5, 1e-6), terms_needed(0.3, 0.1, 1e-6), terms_needed(1, -0.9, 1e-6))
    # 21 6 126

The harmonic series against the $`p`$-series with $`p = 2`$, with a million terms each:

    import numpy as np

    n = np.arange(1, 10 ** 6 + 1, dtype=float)
    H = np.cumsum(1 / n)                                       # H_1, H_2, ..., H_1000000
    print(round(H[9], 4), round(H[999], 4), round(H[-1], 4))   # 2.929 7.4855 14.3927
    print(round(np.log(n[-1]) + 0.5772156649, 4))              # 14.3927  (ln n + gamma)
    print(int(np.argmax(H > 10)) + 1)                          # 12367 terms to pass 10
    print(all(H[2 ** k - 1] >= 1 + k / 2 for k in range(1, 20)))   # True: H_(2^k) >= 1 + k/2
    print(round(np.sum(1 / n ** 2), 6), round(np.pi ** 2 / 6, 6))  # 1.644933 1.644934

The alternating series for $`\ln 2`$ with its error bound, the series for $`e`$, and the ratio test applied to exact fractions:

    s100 = sum((-1) ** (k + 1) / k for k in range(1, 101))
    print(round(s100, 4), round(math.log(2), 4), abs(s100 - math.log(2)) <= 1 / 101)
    # 0.6882 0.6931 True      the error is below the first omitted term

    total, term, k = 0.0, 1.0, 0
    while term >= 1e-12:                               # add 1/k! until the terms are tiny
        total += term
        k += 1
        term /= k
    print(k, f"{total:.12f}", f"{math.e:.12f}")        # 15 2.718281828458 2.718281828459

    terms = {"1/n!": lambda n: Fraction(1, math.factorial(n)),
             "n^2/2^n": lambda n: Fraction(n * n, 2 ** n),
             "3^n/n^2": lambda n: Fraction(3 ** n, n * n),
             "1/n": lambda n: Fraction(1, n)}
    for name, a in terms.items():
        print(name, round(float(a(201) / a(200)), 4))
    # 1/n! 0.005   n^2/2^n 0.505   3^n/n^2 2.9702   1/n 0.995  (ratio -> 1: inconclusive)

### Lab 3: Sequences and series in AI

Discounted return and the effective horizon:

    import math
    import numpy as np

    def discounted_return(rewards, gamma):
        return sum(r * gamma ** t for t, r in enumerate(rewards))

    def effective_horizon(gamma, coverage=0.95):       # smallest N with 1 - gamma^N >= coverage
        n = max(1, math.ceil(math.log(1 - coverage) / math.log(gamma)))
        while 1 - gamma ** n < coverage:
            n += 1
        while n > 1 and 1 - gamma ** (n - 1) >= coverage:
            n -= 1
        return n

    print(round(discounted_return([1, 0, 0, 5], 0.9), 4))         # 4.645
    for g in (0.9, 0.99):
        print(g, round(1 / (1 - g), 6), effective_horizon(g))        # 0.9 10.0 29   0.99 100.0 299
    print(round(discounted_return([1] * 2000, 0.99), 6))          # 100.0: r / (1 - gamma)

Learning-rate schedules, and the Robbins–Monro sums:

    exp_decay  = lambda eta0, g, t: eta0 * g ** t
    step_decay = lambda eta0, drop, every, t: eta0 * drop ** (t // every)
    warmup     = lambda eta_max, W, t: eta_max * min(1.0, (t + 1) / W)

    print([round(exp_decay(0.1, 0.9, t), 5) for t in (0, 10, 20)])   # [0.1, 0.03487, 0.01216]
    print([step_decay(0.1, 0.5, 10, t) for t in (0, 9, 10, 25)])     # [0.1, 0.1, 0.05, 0.025]
    print([round(warmup(0.001, 5, t), 6) for t in range(7)])
    # [0.0002, 0.0004, 0.0006, 0.0008, 0.001, 0.001, 0.001]

    t = np.arange(1, 10 ** 6 + 1, dtype=float)
    for name, a in (("1/t", 1 / t), ("1/sqrt(t)", 1 / np.sqrt(t)), ("0.9^t", 0.9 ** t)):
        print(f"{name:<10} sum = {a.sum():10.4f}   sum of squares = {(a ** 2).sum():8.4f}")
    # 1/t        sum =    14.3927   sum of squares =   1.6449
    # 1/sqrt(t)  sum =  1998.5401   sum of squares =  14.3927
    # 0.9^t      sum =     9.0000   sum of squares =   4.2632

Gradient descent on $`f(w) = \frac{\lambda}{2}w^2`$ is a geometric sequence with ratio $`1 - \eta\lambda`$, and it converges exactly when $`|1 - \eta\lambda| < 1`$:

    def gd_quadratic(lam, eta, w0=1.0, steps=10):
        ws = [w0]
        for _ in range(steps):
            ws.append(ws[-1] - eta * lam * ws[-1])
        return ws

    def steps_to_tolerance(lam, eta, w0=1.0, tol=1e-6):
        r = abs(1 - eta * lam)
        if r >= 1:
            return None                                # never gets below the tolerance
        t, w = 0, abs(w0)
        while w >= tol:
            w *= r
            t += 1
        return t

    for eta in (0.1, 0.5, 0.9, 1.0, 1.1):
        r = 1 - eta * 2.0
        print(eta, round(r, 2), np.round(gd_quadratic(2.0, eta, 1.0, 4), 3),
              abs(r) < 1, steps_to_tolerance(2.0, eta))
    # 0.1 0.8 [1.    0.8   0.64  0.512 0.41 ] True 62
    # 0.5 0.0 [1. 0. 0. 0. 0.] True 1
    # 0.9 -0.8 [ 1.    -0.8    0.64  -0.512  0.41 ] True 62
    # 1.0 -1.0 [ 1. -1.  1. -1.  1.] False None
    # 1.1 -1.2 [ 1.    -1.2    1.44  -1.728  2.074] False None

The exponential moving average with and without bias correction, and the geometric frequencies of the positional encoding:

    def ema(xs, beta=0.9, bias_correction=True):
        m, out = 0.0, []
        for t, x in enumerate(xs, start=1):
            m = beta * m + (1 - beta) * x
            out.append(m / (1 - beta ** t) if bias_correction else m)
        return np.array(out)

    print(np.round(ema([1] * 5, bias_correction=False), 4))   # [0.1    0.19   0.271  0.3439 0.4095]
    print(np.round(ema([1] * 5), 4))                          # [1. 1. 1. 1. 1.]

    def pe_frequencies(d, base=10000.0):
        return base ** (-2 * np.arange(d // 2) / d)

    w = pe_frequencies(8)
    print(np.round(w, 4), np.round(w[1:] / w[:-1], 4))        # [1.    0.1   0.01  0.001] [0.1 0.1 0.1]
    print([round(float(v), 2) for v in 2 * np.pi / w])        # [6.28, 62.83, 628.32, 6283.19]

### Lab 4: Sequences in data

Differences, ratios, and logarithms identify the kind of sequence; partial sums give moving averages:

    import math
    import numpy as np

    n = np.arange(1, 9)
    arith, geom = 3 + 2 * (n - 1), 5 * 2.0 ** (n - 1)
    print(np.diff(arith))                          # [2 2 2 2 2 2 2]        constant difference
    print(geom[1:] / geom[:-1])                    # [2. 2. 2. 2. 2. 2. 2.] constant ratio
    print(np.round(np.diff(np.log(geom)), 6))      # 0.693147 seven times: log is arithmetic

    def moving_average(x, k):
        s = np.concatenate(([0.0], np.cumsum(x)))  # partial sums S_0, S_1, ...
        return (s[k:] - s[:-k]) / k                # window mean = (S_(i+k) - S_i) / k

    print(np.round(moving_average([3, 5, 9, 7, 11], 3), 3))             # [5.667 7. 9.]
    print(moving_average([2, 4, 6, 8, 10, 12, 14], 3))                  # [ 4.  6.  8. 10. 12.]

Estimating a growth rate from noisy geometric data, and doubling times:

    rng = np.random.default_rng(0)
    y = 100 * 1.05 ** np.arange(24) * np.exp(rng.normal(0, 0.01, 24))     # 5
    slope, intercept = np.polyfit(np.arange(24), np.log(y), 1)            # a line through ln y
    print(round(math.exp(slope), 3), round(math.exp(intercept), 1))       # 1.05 99.9 (about)

    for rate in (0.01, 0.06, 0.07, 0.10):
        print(rate, round(math.log(2) / math.log(1 + rate), 3), round(72 / (100 * rate), 3))
    # 0.01 69.661 72.0 | 0.06 11.896 12.0 | 0.07 10.245 10.286 | 0.1 7.273 7.2

Finally, a loan. The payment comes from the geometric sum, the schedule is a recursion, and the present value of the payments equals the principal:

    def loan_payment(L, annual_rate, months):
        i = annual_rate / 12
        return L / months if i == 0 else L * i / (1 - (1 + i) ** (-months))

    def amortization(L, annual_rate, months):
        i, pay = annual_rate / 12, loan_payment(L, annual_rate, months)
        balance, rows = L, []
        for m in range(1, months + 1):
            interest = balance * i
            balance -= pay - interest
            rows.append((m, round(interest, 2), round(pay - interest, 2), round(balance, 2) + 0.0))
        return pay, rows

    pay, rows = amortization(10000, 0.06, 12)
    print(round(pay, 2), round(12 * pay - 10000, 2))        # 860.66 327.97  (payment, interest)
    print(rows[0], rows[-1])        # (1, 50.0, 810.66, 9189.34) (12, 4.28, 856.38, 0.0)
    print(round(sum(pay * 1.005 ** -k for k in range(1, 13)), 2))     # 10000.0

> **AI Connection: What the lab shows**
>
> Formulas for sums are checked against loops, and convergence is checked against tolerances: a closed form, a logarithm for the number of terms, and a brute-force confirmation. Exact fractions remove rounding from the algebra, while a million-term NumPy sum shows how slowly the harmonic series grows. The same geometric sequence then appears as a loan balance, a discount weight, a learning-rate schedule, a gradient-descent iterate, an exponential average, and a set of positional frequencies.

### Lab exercises

1.  **(Basic)** Write `classify(seq)` that returns the common difference and/or common ratio of a list of at least three numbers (exactly, with `Fraction`), an empty result if it is neither, and raises `ValueError` for fewer than three terms. Test it on $`5, 5, 5`$ and on $`0, 0, 0`$ and explain the difference.

2.  **(Applied)** Write `geometric_sum(a1, r, n)` from the closed formula, with the special case $`r = 1`$, and check it against a plain loop for hundreds of random choices of $`a_1`$, $`r`$ (including negative and fractional ratios), and $`n`$.

3.  **(Applied)** Write `terms_needed(a1, r, eps)` that returns the smallest $`n \ge 1`$ with $`|S - S_n| < \varepsilon`$ for a convergent geometric series. Use a logarithm for a first guess and a loop to repair it, and verify that $`n - 1`$ terms are *not* enough.

4.  **(Applied)** Write `discounted_return(rewards, gamma)` and `effective_horizon(gamma, coverage)`. Show that the return of a long constant-reward sequence approaches $`\frac{r}{1 - \gamma}`$.

5.  **(Coding)** Write `ema(xs, beta, bias_correction)` and verify, for random data, that the unrolled sum $`(1 - \beta)\sum_k \beta^{t-k}x_k`$ gives the same last value, and that the corrected average of a constant sequence is that constant at every step.

6.  **(Challenge)** Write `loan_schedule(principal, annual_rate, months)` that returns the monthly payment and the table of (month, interest, principal paid, balance). Check that the final balance is $`0`$, that the interest column plus the principal equals the total of the payments, and handle a rate of $`0`$.

## Common Mistakes to Avoid

1.  **Using $`n`$ instead of $`n - 1`$** in $`a_1 + (n-1)d`$ and $`a_1 r^{\,n-1}`$, and mixing the index $`1`$ of mathematics with the index $`0`$ of Python.

2.  **Confusing a sequence with a series.** The sequence $`1, \frac{1}{2}, \frac{1}{4}, \ldots`$ converges to $`0`$; the series $`1 + \frac{1}{2} + \frac{1}{4} + \cdots`$ converges to $`2`$.

3.  **Applying $`S_n = a_1\frac{1 - r^n}{1 - r}`$ when $`r = 1`$,** which divides by zero. The sum is $`n\,a_1`$.

4.  **Using $`\frac{a_1}{1 - r}`$ when $`|r| \ge 1`$.** The formula is meaningful only for $`|r| < 1`$; for $`r = 2`$ it would give $`-a_1`$ for a series that grows without bound.

5.  **Believing that terms tending to zero make a series converge.** The harmonic series is the counterexample; the divergence test works only in one direction.

6.  **Judging convergence from a table of partial sums.** $`H_{10^6} = 14.39`$ looks like a limit and is not. Prove convergence or divergence with a test.

7.  **Writing that $`0.999\ldots`$ is “just under $`1`$”.** It is a limit, and the limit is exactly $`1`$.

8.  **Forgetting the bias correction** of an exponential average in the first steps, so that the averages start near $`0`$ whatever the data.

9.  **Choosing a learning rate without checking $`\eta < \frac{2}{\lambda}`$** for the steepest direction: above the threshold the iterates oscillate with growing size.

10. **Comparing floating-point numbers of a recursion with “=”.** Test closeness with a tolerance, as in Chapter 9: $`|a_n - L| < \varepsilon`$.

## Summary

A sequence is an ordered list of numbers given by an explicit formula or by a recursive rule, and its long-term behavior is described by its limit: $`a_n \to L`$ if for every tolerance $`\varepsilon`$ the terms eventually satisfy $`|a_n - L| < \varepsilon`$. An arithmetic sequence adds a constant $`d`$ (the $`n`$th term is $`a_1 + (n-1)d`$ and the sum of $`n`$ terms is $`\frac{n}{2}(a_1 + a_n)`$); a geometric sequence multiplies by a constant $`r`$ (the $`n`$th term is $`a_1 r^{n-1}`$ and the sum is $`a_1\frac{1 - r^n}{1 - r}`$, or $`n\,a_1`$ when $`r = 1`$). They model constant amounts and constant percentages: savings, compound interest, depreciation, loan payments, and the sizes of trees. A series is the sum of the terms of a sequence, and an infinite series converges when its partial sums converge. A geometric series converges to $`\frac{a_1}{1 - r}`$ exactly when $`|r| < 1`$, which explains repeating decimals and $`0.999\ldots = 1`$. Terms that tend to zero are necessary but not sufficient: the harmonic series diverges, the $`p`$-series converges exactly for $`p > 1`$, and tests such as comparison, the ratio test, and the alternating-series test settle most other cases; telescoping series and remainders give exact sums and error bounds.

In AI, geometric series define the discounted return $`\frac{r}{1 - \gamma}`$ and its effective horizon; sequences and series define learning-rate schedules (warm-up is arithmetic, decay is geometric) and the Robbins–Monro conditions $`\sum\eta_t = \infty`$, $`\sum\eta_t^2 < \infty`$; gradient descent on a quadratic is a geometric sequence with ratio $`1 - \eta\lambda`$ that converges exactly when $`0 < \eta < \frac{2}{\lambda}`$; exponential moving averages are geometric weights whose sum $`1 - \beta^t`$ explains the bias correction of Adam; positional encodings use a geometric sequence of frequencies; and differences, cumulative sums, moving averages, and logarithms are the basic tools for sequences of data.

### Key terms

sequence, term, index, finite and infinite sequence, explicit formula, recursive definition, Fibonacci sequence; increasing, decreasing, monotone, bounded; limit, convergence, divergence, tolerance $`\varepsilon`$; sigma notation, partial sum, series; arithmetic sequence, common difference; geometric sequence, common ratio; compound interest, depreciation, doubling time, amortization; infinite series, remainder (tail), geometric series, divergence test, harmonic series, $`p`$-series, comparison test, telescoping series, alternating series, ratio test; discounted return, discount factor, effective horizon; learning-rate schedule, warm-up, exponential and step decay, Robbins–Monro conditions; exponential moving average, bias correction; positional encoding; difference, cumulative sum, moving average, growth rate.

## Exercises

1.  Classify each sequence as arithmetic, geometric, both, or neither, and give $`d`$ or $`r`$: (a) $`7, 11, 15, 19`$; (b) $`2, 6, 18, 54`$; (c) $`1, 4, 9, 16`$; (d) $`80, 40, 20, 10`$; (e) $`5, 5, 5, 5`$.

2.  Find the $`20`$th term of $`5, 8, 11, \ldots`$ and the $`8`$th term of $`3, 6, 12, \ldots`$.

3.  An arithmetic sequence has $`a_4 = 14`$ and $`a_9 = 34`$. Find $`d`$, $`a_1`$, and $`a_{20}`$.

4.  Find $`1 + 2 + \cdots + 200`$ and the sum of the first $`15`$ terms of $`3, 7, 11, \ldots`$.

5.  Find the sum of all multiples of $`5`$ from $`5`$ to $`200`$.

6.  Find the sum of the first $`8`$ terms of $`3, 6, 12, \ldots`$ and of the first $`6`$ terms of $`81, 27, 9, \ldots`$.

7.  A culture of $`500`$ bacteria triples every hour. How many are there after $`6`$ hours?

8.  A laptop worth $`2000`$ loses $`25\%`$ of its value each year. What is it worth after $`3`$ years? After how many whole years is it worth less than $`500`$?

9.  A person saves $`50`$ in the first month and $`5`$ more each following month, for $`24`$ months. What is the last deposit and the total saved?

10. An investment of $`2000`$ grows at $`4\%`$ per year. What is it worth after $`8`$ years, and how long does it take to double?

11. For which $`n`$ is $`\left|\frac{1}{n}\right| < 0.01`$? For which $`n`$ is $`\left|\frac{2n + 1}{n} - 2\right| < 0.001`$?

12. Show that $`a_n = \frac{4n - 1}{n + 1} \to 4`$ by computing $`|a_n - 4|`$, and find the smallest $`N`$ such that $`|a_n - 4| < 0.01`$ for all $`n \ge N`$.

13. Write as fractions: $`0.777\ldots`$, $`0.4545\ldots`$, and $`0.08333\ldots`$.

14. Find the sum, or say that the series diverges: (a) $`6 + 2 + \frac{2}{3} + \cdots`$; (b) $`10 - 5 + 2.5 - \cdots`$; (c) $`5 + 10 + 20 + \cdots`$. For which $`x`$ does $`1 + x + x^2 + \cdots`$ converge, and what is its sum?

15. A ball is dropped from $`10`$ m and rebounds to $`60\%`$ of its previous height each time. What total distance does it travel before coming to rest?

16. How many terms of $`1 + \frac{1}{3} + \frac{1}{9} + \cdots`$ guarantee an error below $`0.001`$?

17. \(a\) Show that $`H_8 = 1 + \frac{1}{2} + \cdots + \frac{1}{8} > 2.5`$ by grouping the terms, and explain why this proves that the harmonic series diverges. (b) Which of $`\sum\frac{1}{n^{1.5}}`$, $`\sum\frac{1}{\sqrt{n}}`$, $`\sum\frac{1}{n^3}`$ converge?

18. Use the ratio test on (a) $`\sum\frac{n}{2^n}`$, (b) $`\sum\frac{2^n}{n^2}`$, (c) $`\sum\frac{5^n}{n!}`$, (d) $`\sum\frac{1}{n^3}`$. What does the test say about (d), and how do you decide that series?

19. The series $`1 - \frac{1}{3} + \frac{1}{5} - \frac{1}{7} + \cdots`$ converges to $`\frac{\pi}{4}`$. Compute the partial sum of $`4`$ terms, the error bound from the alternating series test, and the true error.

20. Show that $`\frac{1}{k(k+2)} = \frac{1}{2}\left(\frac{1}{k} - \frac{1}{k+2}\right)`$ and find $`\sum_{k=1}^{\infty}\frac{1}{k(k+2)}`$.

21. An agent receives reward $`2`$ at every step with $`\gamma = 0.95`$. Find the discounted return and the number of steps that carry $`95\%`$ of it. What is the return of the rewards $`0, 0, 10`$ with $`\gamma = 0.5`$?

22. A learning rate is $`\eta_t = 0.05 \cdot 0.8^{t}`$ for $`t = 0, 1, 2, \ldots`$. Find $`\sum\eta_t`$. If every gradient has norm at most $`3`$, how far can the parameters move from their starting point?

23. For $`f(w) = \frac{5}{2}w^2`$ find the learning rates for which gradient descent converges. With $`\eta = 0.1`$ and $`w_0 = 2`$ find $`w_3`$. What happens for $`\eta = 0.4`$?

24. With $`\beta = 0.8`$ and the constant input $`1, 1, 1`$ compute the exponential moving averages without and with bias correction. What is the effective window $`\frac{1}{1 - \beta}`$?

25. For the sinusoidal positional encoding with $`d = 16`$, find the ratio of consecutive frequencies, the last frequency $`\omega_7`$, and its wavelength $`\frac{2\pi}{\omega_7}`$.

26. Compute the moving averages with window $`3`$ of $`4, 8, 6, 12, 10, 14`$ using partial sums, and check one of them directly.

27. A loan of $`5000`$ at $`12\%`$ per year is repaid in $`6`$ monthly payments. Find the payment, the total interest, and the interest and principal of the first month.

28. **Challenge.** Prove $`S_n = a_1\frac{1 - r^n}{1 - r}`$ by subtracting $`rS_n`$ from $`S_n`$, and use it to prove that $`\sum_{k=0}^{\infty}a_1 r^k = \frac{a_1}{1 - r}`$ for $`|r| < 1`$.

29. **Challenge.** Prove by induction that $`1 + 3 + 5 + \cdots + (2n - 1) = n^2`$, and deduce that the differences of the squares $`n^2`$ are the odd numbers.

### Answers to exercises

1.  \(a\) arithmetic, $`d = 4`$. (b) geometric, $`r = 3`$. (c) neither (the differences $`3, 5, 7`$ are not equal and the ratios $`4, 2.25, 1.78`$ are not equal). (d) geometric, $`r = \frac{1}{2}`$. (e) both: $`d = 0`$ and $`r = 1`$.

2.  $`a_{20} = 5 + 19 \cdot 3 = 62`$. The $`8`$th term is $`3 \cdot 2^7 = 384`$.

3.  Five steps lead from $`a_4`$ to $`a_9`$, so $`d = \frac{34 - 14}{5} = 4`$, $`a_1 = 14 - 3 \cdot 4 = 2`$, and $`a_{20} = 2 + 19 \cdot 4 = 78`$.

4.  $`\frac{200 \cdot 201}{2} = 20100`$. For $`3, 7, 11, \ldots`$: $`a_{15} = 3 + 14 \cdot 4 = 59`$ and $`S_{15} = \frac{15}{2}(3 + 59) = 465`$.

5.  The multiples are $`5 \cdot 1, \ldots, 5 \cdot 40`$: $`40`$ terms, $`S = \frac{40}{2}(5 + 200) = 4100`$.

6.  $`S_8 = 3\,(2^8 - 1) = 765`$. For $`81, 27, \ldots`$ with $`r = \frac{1}{3}`$: $`S_6 = 81\cdot\frac{1 - 3^{-6}}{1 - 1/3} = \frac{364}{3} \approx 121.33`$ (check: $`81 + 27 + 9 + 3 + 1 + \frac{1}{3}`$).

7.  $`500 \cdot 3^6 = 364{,}500`$ (this is the seventh term of the sequence starting at $`500`$).

8.  After $`3`$ years $`2000 \cdot 0.75^3 = 843.75`$. The values after $`4`$ and $`5`$ years are $`632.81`$ and $`474.61`$, so it is below $`500`$ after $`5`$ years (indeed $`0.75^n < 0.25`$ needs $`n > \frac{\ln 0.25}{\ln 0.75} \approx 4.82`$).

9.  $`a_{24} = 50 + 23 \cdot 5 = 165`$ and $`S_{24} = \frac{24}{2}(50 + 165) = 2580`$.

10. $`2000 \cdot 1.04^8 \approx 2737.14`$. Doubling time $`\frac{\ln 2}{\ln 1.04} \approx 17.67`$ years.

11. $`\frac{1}{n} < 0.01`$ for $`n > 100`$, that is $`n \ge 101`$. Since $`\frac{2n+1}{n} - 2 = \frac{1}{n}`$, we need $`n > 1000`$, that is $`n \ge 1001`$.

12. $`a_n - 4 = \frac{4n - 1 - 4n - 4}{n + 1} = \frac{-5}{n + 1}`$, so $`|a_n - 4| = \frac{5}{n+1}`$, which tends to $`0`$. It is below $`0.01`$ when $`n + 1 > 500`$, so $`N = 500`$ (for $`n = 499`$ the distance is exactly $`0.01`$, not less).

13. $`\frac{7}{9}`$; $`\frac{45}{99} = \frac{5}{11}`$; $`0.08333\ldots`$ has non-repeating part $`08`$ and repeating part $`3`$, so it equals $`\frac{83 - 8}{100 \cdot 9} = \frac{75}{900} = \frac{1}{12}`$.

14. \(a\) $`r = \frac{1}{3}`$, sum $`\frac{6}{1 - 1/3} = 9`$. (b) $`r = -\frac{1}{2}`$, sum $`\frac{10}{1 + 1/2} = \frac{20}{3}`$. (c) $`r = 2`$, $`|r| \ge 1`$, diverges. The series $`\sum x^k`$ converges for $`|x| < 1`$, that is $`-1 < x < 1`$, to $`\frac{1}{1 - x}`$.

15. Down $`10`$; then each bounce goes up and down: $`2\,(6 + 3.6 + 2.16 + \cdots) = 2 \cdot \frac{6}{1 - 0.6} = 30`$. Total $`10 + 30 = 40`$ m.

16. $`S = \frac{1}{1 - 1/3} = 1.5`$ and the tail is $`1.5\left(\frac{1}{3}\right)^n`$. For $`n = 6`$ it is $`0.00206`$ (too large) and for $`n = 7`$ it is $`0.00069 < 0.001`$, so $`7`$ terms.

17. \(a\) $`1 + \frac{1}{2} + \left(\frac{1}{3} + \frac{1}{4}\right) + \left(\frac{1}{5} + \cdots + \frac{1}{8}\right) > 1 + \frac{1}{2} + \frac{1}{2} + \frac{1}{2} = 2.5`$ (the true value is $`2.718`$). Every further block from $`\frac{1}{2^k + 1}`$ to $`\frac{1}{2^{k+1}}`$ also exceeds $`\frac{1}{2}`$, so $`H_{2^k} \ge 1 + \frac{k}{2}`$ has no bound. (b) $`p = 1.5`$: converges; $`p = \frac{1}{2}`$: diverges; $`p = 3`$: converges.

18. \(a\) $`\rho = \lim\frac{1}{2}\cdot\frac{n+1}{n} = \frac{1}{2} < 1`$: converges. (b) $`\rho = \lim 2\left(\frac{n}{n+1}\right)^2 = 2 > 1`$: diverges. (c) $`\rho = \lim\frac{5}{n+1} = 0`$: converges. (d) $`\rho = 1`$: the test is inconclusive; the series is a $`p`$-series with $`p = 3 > 1`$, so it converges.

19. $`S_4 = 1 - \frac{1}{3} + \frac{1}{5} - \frac{1}{7} \approx 0.7238`$. The bound is the first omitted term, $`\frac{1}{9} \approx 0.111`$. The true error is $`\frac{\pi}{4} - 0.7238 \approx 0.0616`$, within the bound.

20. $`\frac{1}{2}\left(\frac{1}{k} - \frac{1}{k+2}\right) = \frac{1}{2}\cdot\frac{(k+2) - k}{k(k+2)} = \frac{1}{k(k+2)}`$. The partial sum telescopes (the terms $`\frac{1}{3}, \frac{1}{4}, \ldots`$ cancel): $`S_n = \frac{1}{2}\left(1 + \frac{1}{2} - \frac{1}{n+1} - \frac{1}{n+2}\right)`$, which tends to $`\frac{1}{2}\cdot\frac{3}{2} = \frac{3}{4}`$.

21. $`G = \frac{2}{1 - 0.95} = 40`$. The first $`N`$ steps carry $`1 - 0.95^N`$: $`0.9490`$ for $`N = 58`$ and $`0.9515`$ for $`N = 59`$, so $`59`$ steps. For $`0, 0, 10`$ with $`\gamma = 0.5`$: $`10 \cdot 0.5^2 = 2.5`$.

22. $`\sum\eta_t = \frac{0.05}{1 - 0.8} = 0.25`$. By the triangle inequality $`|w_T - w_0| \le \sum\eta_t|g_t| \le 3 \cdot 0.25 = 0.75`$.

23. The ratio is $`1 - 5\eta`$ and $`|1 - 5\eta| < 1`$ means $`0 < \eta < 0.4`$. For $`\eta = 0.1`$: $`r = 0.5`$ and $`w_3 = 2 \cdot 0.5^3 = 0.25`$. For $`\eta = 0.4`$: $`r = -1`$, so $`w_t = 2, -2, 2, \ldots`$: it oscillates and does not converge.

24. Without correction $`m = 0.2,\ 0.36,\ 0.488`$. With the correction $`\frac{m_t}{1 - 0.8^t}`$: $`\frac{0.2}{0.2} = 1`$, $`\frac{0.36}{0.36} = 1`$, $`\frac{0.488}{0.488} = 1`$. The effective window is $`\frac{1}{1 - 0.8} = 5`$.

25. The ratio is $`10000^{-2/16} = 10000^{-1/8} = 10^{-1/2} \approx 0.3162`$. $`\omega_7 = 10000^{-14/16} = 10^{-3.5} \approx 3.16 \times 10^{-4}`$, and the wavelength is $`2\pi \cdot 10^{3.5} \approx 19{,}869`$.

26. Partial sums: $`0, 4, 12, 18, 30, 40, 54`$. The averages are $`\frac{18 - 0}{3} = 6`$, $`\frac{30 - 4}{3} = 8.67`$, $`\frac{40 - 12}{3} = 9.33`$, $`\frac{54 - 18}{3} = 12`$. Check the first: $`\frac{4 + 8 + 6}{3} = 6`$.

27. $`i = 0.01`$, so $`P = \frac{5000 \cdot 0.01}{1 - 1.01^{-6}} \approx 862.74`$. The total interest is $`6 \cdot 862.74 - 5000 \approx 176.45`$. In the first month the interest is $`5000 \cdot 0.01 = 50.00`$ and the principal repaid is $`862.74 - 50 = 812.74`$, leaving a balance of $`4187.26`$.

28. $`S_n = a_1 + a_1 r + \cdots + a_1 r^{n-1}`$ and $`rS_n = a_1 r + \cdots + a_1 r^{n}`$, so $`S_n - rS_n = a_1 - a_1 r^n`$ and, for $`r \ne 1`$, $`S_n = a_1\frac{1 - r^n}{1 - r}`$. If $`|r| < 1`$ then $`r^n \to 0`$, so $`S_n \to \frac{a_1}{1 - r}`$, which is the sum of the infinite series by definition.

29. For $`n = 1`$: $`1 = 1^2`$. If $`1 + 3 + \cdots + (2n - 1) = n^2`$, adding the next term gives $`n^2 + (2n + 1) = (n + 1)^2`$, so the statement holds for $`n + 1`$, and by induction for all $`n`$. Subtracting the statement for $`n`$ from that for $`n + 1`$ gives $`(n+1)^2 - n^2 = 2n + 1`$: the differences of consecutive squares are the odd numbers $`3, 5, 7, \ldots`$

## References

- Larson, R., and Hostetler, R. P. (2013). *Precalculus with Limits*. Cengage Learning.

- Stewart, J. (2015). *Calculus: Early Transcendentals*. Cengage Learning.

- Goodfellow, I., Bengio, Y., and Courville, A. (2016). *Deep Learning*. MIT Press.

- Graham, R. L., Knuth, D. E., and Patashnik, O. (1994). *Concrete Mathematics*. Addison-Wesley.

- Sutton, R. S., and Barto, A. G. (2018). *Reinforcement Learning: An Introduction*, 2nd ed. MIT Press.

- Robbins, H., and Monro, S. (1951). A stochastic approximation method. *The Annals of Mathematical Statistics*, 22(3), 400–407.

- Kingma, D. P., and Ba, J. (2015). Adam: a method for stochastic optimization. *International Conference on Learning Representations*.

- Vaswani, A., et al. (2017). Attention is all you need. *Advances in Neural Information Processing Systems*, 30.

- Hochreiter, S., and Schmidhuber, J. (1997). Long short-term memory. *Neural Computation*, 9(8), 1735–1780.

- Box, G. E. P., Jenkins, G. M., Reinsel, G. C., and Ljung, G. M. (2015). *Time Series Analysis: Forecasting and Control*, 5th ed. Wiley.

- Harris, C. R., et al. (2020). Array programming with NumPy. *Nature*, 585, 357–362.

# Word Problems and Mathematical Modeling

## Introduction

Mathematical modeling is the process of translating real-world situations into mathematical language and equations. It is essential for problem-solving in a wide range of fields, including science, business, and artificial intelligence. By constructing models, we can analyze, predict, and optimize outcomes based on mathematical logic and structure. Every earlier chapter supplied a tool: equations and inequalities (Chapter 9), sequences and series (Chapter 10). This chapter is about *using* the tools: deciding which one a situation calls for, setting it up correctly, and judging whether the answer can be trusted.

Word problems serve as a bridge between abstract mathematics and practical situations. They challenge learners to extract meaningful quantities, relationships, and constraints from textual descriptions. For instance, if a factory produces $`200`$ widgets per day and each widget sells for $`\$5`$, students are expected to compute daily revenue as $`200 \times 5 = 1000`$. This not only reinforces arithmetic skills but also cultivates a mindset for structured thinking. The arithmetic here is trivial; the real step, which no calculator performs, is recognizing that “per day” and “each” mean *multiply*.

The ability to model real-world phenomena is foundational in AI. Algorithms often rely on abstracted representations of tasks, such as converting human behavior into numerical patterns or modeling the dynamics of a robot’s movement using differential equations. Understanding how to translate narrative data into formal logic is critical in designing intelligent systems. The same skill is now measured in AI itself: benchmarks of grade-school word problems are used to test whether language models can turn a short story into the right sequence of calculations.

### The modeling cycle

Almost every successful application of mathematics follows the same loop, shown in Figure <a href="#fig:cycle" data-reference-type="ref" data-reference="fig:cycle">11.1</a>. We start from a real situation and decide which quantities matter and which can be ignored (the **assumptions**). We express the relationships between the quantities as equations, inequalities, or functions (the **model**). We solve the model with mathematics, and then **interpret** the solution back in the language of the situation. Finally we **validate**: we compare the prediction with reality, and if they disagree we return to the assumptions and improve the model. A model is never “right” in an absolute sense; it is more or less *useful* for a purpose.

<figure id="fig:cycle" data-latex-placement="H">
<p>*[Figure omitted in the Markdown version; see the PDF.]*</p>
<figcaption>The modeling cycle. Mathematics is used in the two boxes on the right; most errors are made in the translation steps on the left and in the final check.</figcaption>
</figure>

### What you will learn

By the end of this chapter you should be able to:

- follow a systematic procedure to solve a word problem: define variables with units, translate the words into equations or inequalities, solve, check, and answer in a sentence;

- build linear, exponential, quadratic, and piecewise models, and choose between them from the pattern in the data;

- solve the standard problem types: motion, mixture, work, percentage, cost and break-even, and growth problems, including problems with two unknowns;

- fit a line to data by least squares, measure the fit with $`R^2`$ and residuals, and explain why extrapolating beyond the data is dangerous;

- state the assumptions of a model, test its sensitivity, and say what it cannot do;

- use modeling in AI: regression, n-gram language models, route planning, resource and cost estimates, and A/B tests;

- implement all of these in Python and verify the answers by an independent calculation.

The chapter has a code lab (Section 11.6) with scripts and a notebook in the companion repository, and it ends with exercises with answers.

## Steps in Solving Word Problems

Solving a word problem involves a systematic approach to ensure all relevant details are accounted for. The first step is to read the problem carefully and identify what is being asked. Next, we extract the relevant data and determine what mathematical concepts are needed. Then we formulate equations and solve them. Writing these steps down in a fixed order is what turns problem solving from guessing into a procedure, and it is the same discipline a program follows: inputs, a transformation, an output, and a test.

> **Definition: The six steps**
>
> **1. Read** the problem until you can say in one sentence what is asked. **2. Define** a variable for each unknown, with its *unit* (“$`m`$ = number of miles”). **3. Translate** each sentence of the problem into an equation or inequality. **4. Solve** the resulting mathematics. **5. Check** the answer against the original words, not just the equation. **6. Answer** in a complete sentence with the unit.

Consider the problem: “A ride-sharing company charges a base fare of $`\$3`$ plus $`\$2`$ per mile. What is the total cost for a $`10`$-mile ride?” We identify the base fare and the per-mile cost and construct the model $`C = 3 + 2m`$, where $`m`$ is the number of miles. Substituting $`m = 10`$ gives $`C = 3 + 2 \cdot 10 = 23`$. The *answer* is a sentence: the ride costs $`\$23`$. The same model answers the reverse question. If a passenger has $`\$40`$, the condition “cost at most $`40`$” is the inequality $`3 + 2m \le 40`$, which gives $`m \le 18.5`$ miles. Notice that the model is one idea and the questions are many; a good model answers all of them.

Another example: a store sells pens in packs of $`6`$ for $`\$4`$ per pack and notebooks in packs of $`3`$ for $`\$5`$ per pack. If you buy $`2`$ packs of pens and $`3`$ packs of notebooks, the total cost is $`2 \cdot 4 + 3 \cdot 5 = 8 + 15 = 23`$ dollars, and you receive $`2 \cdot 6 = 12`$ pens and $`3 \cdot 3 = 9`$ notebooks. The key is to correctly identify variables and apply the appropriate operations to arrive at a solution. Here the pitfall is the *unit*: the price is per pack, not per pen, and multiplying $`4`$ by the number of pens ($`12`$) would give $`\$48`$, a wrong answer that looks just as plausible.

### Translating words into mathematics

Most word problems are written in a small vocabulary, and each phrase has a standard meaning. Table <a href="#tab:words" data-reference-type="ref" data-reference="tab:words">11.1</a> lists the most common ones. Two of them cause nearly all the sign and order errors: “less than” reverses the order, and “at least” and “at most” are inequalities, not equations.

<div id="tab:words">

| **Words** | **Mathematics** | **Example** |
|:---|:---|:---|
| is, equals, gives, results in | $`=`$ | “the total is $`23`$” $`\to`$ $`C = 23`$ |
| sum, more than, increased by | $`+`$ | “$`5`$ more than $`x`$” $`\to`$ $`x + 5`$ |
| difference, decreased by | $`-`$ | “$`x`$ decreased by $`5`$” $`\to`$ $`x - 5`$ |
| **less than** | $`-`$, order reversed | “$`5`$ less than $`x`$” $`\to`$ $`x - 5`$ (not $`5 - x`$) |
| product, times, of (a fraction or percent) | $`\times`$ | “$`20\%`$ of $`x`$” $`\to`$ $`0.2x`$ |
| per, each, ratio | $`\div`$ or a rate | “$`\$2`$ per mile” $`\to`$ $`2m`$ for $`m`$ miles |
| twice, double, triple | $`2\times`$, $`3\times`$ | “twice a number” $`\to`$ $`2x`$ |
| at least, no less than | $`\ge`$ | “at least $`4`$ notebooks” $`\to`$ $`n \ge 4`$ |
| at most, no more than, up to | $`\le`$ | “at most $`\$40`$” $`\to`$ $`C \le 40`$ |
| within $`a`$ of $`b`$ | $`|x - b| \le a`$ | “within $`2^\circ`$ of $`20^\circ`$” $`\to`$ $`|T - 20| \le 2`$ |

A dictionary for translating the language of word problems.

</div>

For example, “$`5`$ less than twice a number is $`17`$” becomes $`2x - 5 = 17`$, so $`x = 11`$; writing $`5 - 2x = 17`$ would give $`x = -6`$, a different problem. The last row of the table uses the absolute-value inequality of Chapter 9: “a part must be within $`0.05`$ mm of $`12`$ mm” is $`|x - 12| \le 0.05`$, that is $`11.95 \le x \le 12.05`$.

### Problems with two unknowns

Sometimes one variable is not enough. A theater sells $`100`$ tickets for $`\$1000`$. Adult tickets cost $`\$12`$ and child tickets $`\$7`$. Let $`a`$ be the number of adult tickets and $`c`$ the number of child tickets. The two facts give two equations:
``` math
a + c = 100, \qquad 12a + 7c = 1000.
```
Substituting $`c = 100 - a`$ into the second equation gives $`12a + 700 - 7a = 1000`$, so $`5a = 300`$, $`a = 60`$, and $`c = 40`$. The check is the step that catches mistakes: $`60 + 40 = 100`$ tickets and $`12 \cdot 60 + 7 \cdot 40 = 720 + 280 = 1000`$ dollars. As a rule, *a problem with $`k`$ unknowns needs $`k`$ independent facts*; if there are fewer equations than unknowns the problem has many answers, and if the equations contradict each other it has none (the determinant $`a_1b_2 - a_2b_1`$ of the two equations is zero, as in the lab).

### Units and checking

Units are a free error detector. In a motion problem $`\text{distance} = \text{rate} \times \text{time}`$, the units must agree: $`\frac{\text{miles}}{\text{hour}} \times \text{hours} = \text{miles}`$. If the left side comes out in “miles per hour squared” the equation is wrong, whatever the numbers say. Before accepting an answer, run four checks: (1) *substitute* it back into the words, (2) *estimate* the size of the answer roughly (a ride of ten miles at about $`\$2`$ a mile is around $`\$20`$, so $`\$23`$ is believable and $`\$230`$ is not), (3) check the *units*, and (4) check that the answer is *possible*: a negative number of tickets or $`2.5`$ people means that an assumption was violated.

> **Common Pitfall: Solving the wrong question**
>
> A correct solution to the wrong question is a wrong answer. In the theater problem the equations give $`a = 60`$, but the question might ask for the *money* raised by child tickets ($`\$280`$) or the *number* of tickets, and the sentence at the end must say which. Underline the question in the problem before solving, and reread it at step 6.

## Constructing Mathematical Models

Mathematical models often use variables, equations, and functions to represent relationships. A good model should simplify a situation while retaining its essential features. For example, a linear model might be used to describe how sales grow over time, while a quadratic model might be used for projectile motion. Every model has four ingredients: **variables** (quantities that change, such as time $`t`$), **parameters** (numbers fixed within one model, such as a growth rate), **assumptions** (what we ignore or hold constant), and a **purpose** (the question the model must answer). Changing the purpose can change the best model: a map for walking and a map for flying show the same city differently.

### Linear and exponential models

Suppose a company’s revenue $`R`$ is modeled as a function of time: $`R(t) = 5000 + 200t`$, where $`t`$ is measured in months. This implies that the company starts with $`\$5{,}000`$ in revenue and gains $`\$200`$ every month. After $`12`$ months, the revenue will be $`R(12) = 5000 + 200 \cdot 12 = 7400`$. In the language of Chapter 10 this is an *arithmetic* sequence: the same *amount* is added every period. Its graph is a line whose slope $`200`$ is the rate of change and whose intercept $`5000`$ is the starting value.

In another case, imagine a website where the number of users doubles every month. If the site starts with $`1{,}000`$ users, the growth can be modeled using an exponential function: $`U(t) = 1000 \cdot 2^t`$. After $`3`$ months, the number of users would be $`1000 \cdot 2^3 = 8000`$. This is a *geometric* sequence: the same *factor* is applied every period. Figure <a href="#fig:linexp" data-reference-type="ref" data-reference="fig:linexp">11.2</a> compares the two kinds of growth from the same start. After a few periods they differ enormously, which is why it matters to choose the right one: a company that plans for linear growth when its users double will be overwhelmed within months, and one that assumes doubling forever will build capacity that is never used.

<figure id="fig:linexp" data-latex-placement="H">
<p>*[Figure omitted in the Markdown version; see the PDF.]*</p>
<figcaption>A linear and an exponential model with the same value, <span class="math inline">1000</span>, at <span class="math inline"><em>t</em> = 0</span> and the same value, <span class="math inline">2000</span>, at <span class="math inline"><em>t</em> = 1</span>. By <span class="math inline"><em>t</em> = 4</span> the linear model gives <span class="math inline">5000</span> and the exponential model <span class="math inline">16000</span>.</figcaption>
</figure>

### Quadratic and piecewise models

A quantity that rises and then falls is often quadratic. A ball thrown up from a height of $`1.5`$ m with an initial speed of $`20`$ m/s has height $`h(t) = -4.9t^2 + 20t + 1.5`$ meters after $`t`$ seconds, where $`-4.9`$ is half the acceleration of gravity. The highest point of a parabola $`at^2 + bt + c`$ is at its vertex $`t = -\frac{b}{2a} = \frac{20}{9.8} \approx 2.04`$ s, where $`h \approx 21.91`$ m; the ball lands when $`h = 0`$, at $`t \approx 4.16`$ s (the positive root of the quadratic formula). A second example is a fence problem: a farmer has $`100`$ m of fencing and wants a rectangular pen against a wall, so that only three sides need fencing. If the two sides perpendicular to the wall have length $`w`$, the third side has length $`100 - 2w`$ and the area is $`A(w) = w(100 - 2w) = -2w^2 + 100w`$. The vertex is at $`w = \frac{-100}{2 \cdot (-2)} = 25`$, so the best pen is $`25 \times 50`$ m with area $`1250`$ m$`^2`$. Figure <a href="#fig:quad" data-reference-type="ref" data-reference="fig:quad">11.3</a> shows both parabolas.

<figure id="fig:quad" data-latex-placement="H">
<p>*[Figure omitted in the Markdown version; see the PDF.]*</p>
<figcaption>Two quadratic models. In each, the best value is at the vertex of the parabola, <span class="math inline">$t = -\frac{b}{2a}$</span>.</figcaption>
</figure>

Some situations change rule at a threshold, and a **piecewise model** uses one formula for each part. A phone plan costs $`\$20`$ a month, including $`5`$ GB; each extra gigabyte costs $`\$4`$. Then
``` math
C(x) = \begin{cases} 20 & x \le 5,\\ 20 + 4(x - 5) & x > 5, \end{cases}
```
so $`3`$ GB and $`5`$ GB cost $`\$20`$ and $`8`$ GB cost $`\$32`$. Income tax brackets, shipping fees, and the ReLU activation function of neural networks are all piecewise models.

### Choosing a model

How do we decide which model to use? We look at how the quantity *changes*. Table <a href="#tab:choose" data-reference-type="ref" data-reference="tab:choose">11.2</a> lists the usual patterns.

<div id="tab:choose">

| **Pattern in the data** | **Model** | **Example** |
|:---|:---|:---|
| constant *difference* between steps | linear $`y = b + mx`$ | fixed fee plus price per unit |
| constant *ratio* between steps | exponential $`y = a g^x`$ | population, compound interest |
| rises then falls, or has a maximum | quadratic $`y = ax^2 + bx + c`$ | thrown ball, area of a pen |
| different rule above a threshold | piecewise | phone plan, tax brackets |
| product of two quantities is constant | inverse $`y = k/x`$ | time $`=`$ distance $`/`$ speed |

Matching the pattern in the data to a family of models.

</div>

The test is the one of Chapter 10: compute the differences and the ratios of consecutive values. Sales of $`100, 200, 400, 800`$ have ratios $`2, 2, 2`$, so the model is exponential, and the next value is $`1600`$; sales of $`100, 200, 300, 400`$ have constant differences, so the model is linear, and the next value is $`500`$.

### Fitting a model to data

Real data are noisy: they do not lie exactly on any line. To fit a line $`y = mx + b`$ we choose $`m`$ and $`b`$ to make the **residuals** $`y_i - (mx_i + b)`$, the vertical distances from the points to the line, as small as possible in the sense of the least sum of squares. The solution is
``` math
m = \frac{\sum_i (x_i - \bar{x})(y_i - \bar{y})}{\sum_i (x_i - \bar{x})^2}, \qquad b = \bar{y} - m\bar{x},
```
where $`\bar{x}`$ and $`\bar{y}`$ are the averages. The line always passes through the point $`(\bar{x}, \bar{y})`$, and its residuals add up to zero. To measure how well the line fits, we use the **coefficient of determination**
``` math
R^2 = 1 - \frac{\sum_i (y_i - \hat{y}_i)^2}{\sum_i (y_i - \bar{y})^2},
```
the share of the variation of $`y`$ that the line explains: $`R^2 = 1`$ is a perfect fit and $`R^2 = 0`$ is no better than always predicting the average.

> **Example: A small fit by hand**
>
> For the four points $`(1, 3), (2, 5), (3, 8), (4, 9)`$ we have $`\bar{x} = 2.5`$, $`\bar{y} = 6.25`$, $`\sum(x - \bar{x})(y - \bar{y}) = 10.5`$ and $`\sum (x - \bar{x})^2 = 5`$, so $`m = 2.1`$ and $`b = 6.25 - 2.1 \cdot 2.5 = 1`$. The line is $`y = 2.1x + 1`$, and its prediction at $`x = 5`$ is $`11.5`$. The fitted values are $`3.1, 5.2, 7.3, 9.4`$, the residuals are $`-0.1, -0.2, 0.7, -0.4`$ (they sum to $`0`$), the residual sum of squares is $`0.70`$, the total sum of squares is $`22.75`$, and $`R^2 = 1 - \frac{0.70}{22.75} \approx 0.969`$.

In the lab we simulate the revenue model $`R(t) = 5000 + 200t`$ with noise of $`\pm 100`$ for $`12`$ months. The fit recovers a slope of $`200.4`$ per month and an intercept of $`5021`$, with $`R^2 = 0.993`$; it predicts $`7426`$ for month $`12`$, against $`7400`$ from the exact model. For a company with doubling users, the same $`R^2`$ test tells us to abandon the line: a line fitted to $`12`$ noisy months of $`1000\cdot 2^t`$ has $`R^2 = 0.56`$, while a line fitted to the *logarithms* of the data (the method of Chapter 10) has $`R^2 = 0.999`$ and recovers a growth factor of $`2.01`$ per month.

### Assumptions, sensitivity, and the danger of extrapolation

Every model rests on assumptions, and the most important habit of a modeler is to say them aloud: “constant rate”, “no one leaves”, “prices do not change”. We often assume a constant rate of change even if real-life data is noisy. Recognizing the limitations of a model is as important as constructing it. Two checks are routine. A **sensitivity analysis** asks how much the answer changes when an input changes: if the fitted slope $`200.4`$ were $`10\%`$ lower or higher, the forecast for month $`24`$ would be $`9350`$, $`9831`$, or $`10312`$, so a $`10\%`$ error in the slope produces a $`\pm 5\%`$ error in the forecast. And **validation** compares the model with data that were *not* used to build it.

The most dangerous misuse is **extrapolation**, using the model far outside the range of the data. Figure <a href="#fig:extrap" data-reference-type="ref" data-reference="fig:extrap">11.4</a> shows the squares $`y = x^2`$ for $`x = 1, \ldots, 10`$, and the least-squares line through them, $`y = 11x - 22`$. The line looks acceptable inside the data ($`R^2 = 0.95`$), but at $`x = 20`$ it predicts $`198`$ while the truth is $`400`$: half. A good fit only certifies the model *where the data are*.

<figure id="fig:extrap" data-latex-placement="H">
<p>*[Figure omitted in the Markdown version; see the PDF.]*</p>
<figcaption>A line fitted to curved data fits well where the data are (<span class="math inline">1 ≤ <em>x</em> ≤ 10</span>) and fails badly outside them: at <span class="math inline"><em>x</em> = 20</span> it gives <span class="math inline">198</span> instead of <span class="math inline">400</span>.</figcaption>
</figure>

> **AI Connection: A model is a function with parameters**
>
> Everything in machine learning is a model in this sense: a function $`\hat{y} = f(x; \theta)`$ with parameters $`\theta`$ that are chosen to make the residuals small. Linear regression is the line above with several inputs; a neural network is a much more flexible family. The cautions of this section carry over unchanged. A model must be validated on data it has not seen, because a flexible model can fit noise (*overfitting*), and it can fail badly on inputs far from the training data, which is extrapolation under a different name.

## Common Types of Word Problems

Word problems often fall into categories such as motion, mixture, work, percentage, and cost problems. Each type has its typical structure and can be tackled using similar strategies. Recognizing these patterns can speed up the modeling process: the story changes, but the relation between the quantities does not. Table <a href="#tab:types" data-reference-type="ref" data-reference="tab:types">11.3</a> summarizes the key relation for each type; the rest of the section explains them one at a time.

<div id="tab:types">

| **Type** | **Key relation** | **Typical unknown** |
|:---|:---|:---|
| Motion | distance $`=`$ rate $`\times`$ time | time to meet, speed, distance |
| Mixture | amount of substance $`=`$ concentration $`\times`$ volume | volume to add |
| Work | work done $`=`$ rate $`\times`$ time; rates add | time working together |
| Percentage | new $`=`$ old $`\times\,(1 + p/100)`$ | final value, net change |
| Cost and profit | profit $`=`$ revenue $`-`$ cost | break-even quantity |
| Growth and interest | $`a_n = a_1 r^{n-1}`$ (Chapter 10) | value after $`n`$ periods |
| Optimization | vertex of a parabola, or checking cases | best dimensions, best purchase |

Standard types of word problems and the relation behind each.

</div>

### Motion problems

A classic motion problem: “Two trains leave cities $`300`$ miles apart at the same time, one traveling at $`50`$ mph and the other at $`70`$ mph. When will they meet?” Using the equation $`d = rt`$, the combined distance they cover in time $`t`$ is $`50t + 70t = 120t = 300`$, solving gives $`t = 2.5`$ hours. The idea is that when two objects approach each other, their speeds *add*, as if one of them stood still and the other approached at $`120`$ mph.

When one object chases another, the speeds are *subtracted*. Suppose a car leaves at $`60`$ mph and a second car leaves $`2`$ hours later at $`80`$ mph on the same road. When the second car starts, the first is $`60 \cdot 2 = 120`$ miles ahead, and the second gains $`80 - 60 = 20`$ miles per hour, so it catches up after $`\frac{120}{20} = 6`$ hours of driving.

A common trap is the *average speed* of a round trip. If you drive to a town at $`60`$ mph and return at $`40`$ mph, the average speed is *not* $`50`$. Let the one-way distance be $`D`$. The trip takes $`\frac{D}{60} + \frac{D}{40} = \frac{D}{24}`$ hours for a total distance of $`2D`$, so the average is $`\frac{2D}{D/24} = 48`$ mph. In general the average of two speeds over equal distances is the harmonic mean $`\frac{2ab}{a + b}`$, which is always at most the ordinary average $`\frac{a + b}{2}`$ (because $`(a - b)^2 \ge 0`$ rearranges to $`4ab \le (a + b)^2`$). The slower leg takes more *time*, so it counts for more.

### Mixture problems

Mixture problems involve combining substances of different concentrations. The key is to track the *amount of the pure substance*, which is conserved: amount $`=`$ concentration $`\times`$ volume. Suppose you have $`4`$ liters of $`10\%`$ saline and want to reach a $`25\%`$ solution by adding $`x`$ liters of $`50\%`$ saline. The salt in the result is the salt in the parts, so
``` math
0.1 \cdot 4 + 0.5 \cdot x = 0.25\,(4 + x).
```
This gives $`0.4 + 0.5x = 1 + 0.25x`$, so $`0.25x = 0.6`$ and $`x = 2.4`$ liters, and the final volume is $`6.4`$ liters. The check: the salt is $`0.4 + 1.2 = 1.6`$ liters and $`0.25 \cdot 6.4 = 1.6`$. (If the problem instead fixes the *total*, for example “make $`10`$ liters of $`25\%`$ solution from $`10\%`$ and $`50\%`$ saline”, there are two unknowns: $`x + y = 10`$ and $`0.1x + 0.5y = 2.5`$, which give $`x = 6.25`$ liters of $`10\%`$ and $`y = 3.75`$ liters of $`50\%`$.) The target concentration must lie *between* the two ingredients: no amount of $`50\%`$ saline added to $`10\%`$ saline will give $`60\%`$, and a negative answer for $`x`$ is the signal.

### Work problems

In a work problem, if one person can complete a task in $`5`$ hours and another in $`3`$ hours, how long do they take working together? The trick is to work with *rates*, the fraction of the job done per hour. The first does $`\frac{1}{5}`$ of the job per hour, the second $`\frac{1}{3}`$. Rates add, so the combined work rate is $`\frac{1}{5} + \frac{1}{3} = \frac{8}{15}`$ jobs per hour, and the time to complete the task together is $`\frac{15}{8}`$ hours, or $`1.875`$ hours. The answer is *less* than the faster worker’s $`3`$ hours, as it must be: if it were not, the check would flag a mistake. A third worker who needs $`6`$ hours alone brings the combined rate to $`\frac{1}{5} + \frac{1}{3} + \frac{1}{6} = \frac{7}{10}`$ and the time to $`\frac{10}{7} \approx 1.43`$ hours.

A drain is simply a *negative* rate. A tank that one pipe fills in $`4`$ hours and another drains in $`6`$ hours has the net rate $`\frac{1}{4} - \frac{1}{6} = \frac{1}{12}`$, so it takes $`12`$ hours to fill with both pipes open. If the drain were faster than the filler the net rate would be negative and the tank would never fill, which is another sanity check.

### Percentage problems

A percentage change of $`p\%`$ multiplies the amount by $`1 + \frac{p}{100}`$: a $`20\%`$ discount multiplies by $`0.8`$, a $`20\%`$ increase by $`1.2`$. Successive changes *multiply*, they do not add. If a $`\$100`$ item is discounted by $`20\%`$ and the sale price is then raised by $`20\%`$, the price is $`100 \cdot 0.8 \cdot 1.2 = \$96`$, not $`\$100`$: the second change is $`20\%`$ of a smaller amount. In general $`(1 - p)(1 + p) = 1 - p^2 < 1`$, so an increase after an equal decrease never returns to the start; to undo a $`20\%`$ cut you need an increase of $`25\%`$, because $`0.8 \cdot 1.25 = 1`$. In the same way, changes of $`+10\%`$, $`+10\%`$ and $`-10\%`$ applied to $`1000`$ give $`1100`$, $`1210`$, $`1089`$, a net change of $`+8.9\%`$ and not $`+10\%`$. These are geometric sequences, the topic of Chapter 10: the repeated factor $`1 + \frac{p}{100}`$ is the common ratio.

Percentages describe *relative* changes, and they must be distinguished from *absolute* changes in points. If a conversion rate goes from $`12\%`$ to $`15\%`$ the absolute change is $`3`$ percentage points and the relative change is $`\frac{15}{12} - 1 = 25\%`$. Both statements are true, and a report that mixes them up misleads.

### Cost, revenue, and break-even

A business has **fixed costs** that do not depend on the number of units $`x`$ produced (rent, equipment) and a **variable cost** per unit. If the fixed costs are $`\$12{,}000`$, each unit costs $`\$10`$ to make and sells for $`\$25`$, then
``` math
\text{cost } C(x) = 12000 + 10x, \qquad \text{revenue } R(x) = 25x, \qquad \text{profit } P(x) = R(x) - C(x) = 15x - 12000.
```
The **break-even point** is where revenue equals cost: $`15x = 12000`$ gives $`x = 800`$ units, at which revenue and cost are both $`\$20{,}000`$. Selling fewer than $`800`$ units loses money; selling $`1000`$ units gives a profit of $`15 \cdot 1000 - 12000 = \$3000`$. Each unit sold above the break-even adds the **unit margin** $`25 - 10 = \$15`$. The condition for a profit is the inequality $`R(x) > C(x)`$, that is $`x > 800`$ (Figure <a href="#fig:breakeven" data-reference-type="ref" data-reference="fig:breakeven">11.5</a>). The same arithmetic is used to estimate when a project that costs money to build and little to run will pay for itself.

<figure id="fig:breakeven" data-latex-placement="H">
<p>*[Figure omitted in the Markdown version; see the PDF.]*</p>
<figcaption>Revenue and cost lines cross at the break-even point <span class="math inline"><em>x</em> = 800</span>. To the right of it revenue is above cost and the business makes a profit.</figcaption>
</figure>

### Growth, interest, and optimization

Growth problems use the geometric sequences of Chapter 10. An amount of $`\$2000`$ invested at $`3\%`$ per year, compounded annually, is worth $`2000 \cdot 1.03^5 \approx \$2318.55`$ after $`5`$ years; a regular saving plan is a geometric sum. Optimization problems ask for the *best* value of some quantity subject to constraints: the fence and the ball of Section 11.3 are solved by the vertex of a parabola. When the unknowns must be *whole numbers*, the vertex formula is not enough and we check the cases. For example: a budget of $`\$100`$ buys pens at $`\$3`$ and notebooks at $`\$5`$, with at least $`4`$ notebooks required; how many items can be bought at most? With $`n`$ notebooks the remaining money buys $`\lfloor\frac{100 - 5n}{3}\rfloor`$ pens, and the number of items $`p + n`$ is largest at $`n = 4`$: $`26`$ pens and $`4`$ notebooks, a total of $`30`$ items costing $`\$98`$. The constraints are inequalities ($`3p + 5n \le 100`$, $`n \ge 4`$), the tool of Chapter 9, and the reason the optimum sits on the boundary is that money left over is wasted.

## Applications in AI

Mathematical modeling plays a central role in artificial intelligence. Every supervised learning task starts with a model that maps input data to predictions, and each of the problem types above has a counterpart in AI practice.

### Regression: a model that is learned

Linear regression to predict housing prices from square footage and number of rooms is the line-fitting of Section 11.3 with several inputs. This relationship is captured in the form of an equation like
``` math
\text{price} = 50000 + 100\cdot\text{area} + 2000\cdot\text{rooms}.
```
The numbers $`50000`$, $`100`$ and $`2000`$ are the *parameters*: a base price, the price per square foot, and the price per room. In practice they are not given, they are *estimated from data* by least squares, which minimizes the sum of squared residuals. In matrix form the best parameters $`w`$ solve the **normal equations** $`(X^{\top}X)\,w = X^{\top}y`$, where each row of $`X`$ is $`(1, \text{area}, \text{rooms})`$ for one house. In the lab we generate $`200`$ houses from this exact model with a noise of $`\pm \$5000`$, and the fit recovers a price of $`99.7`$ dollars per square foot and $`1672`$ dollars per room (the intercept is less well determined, $`51{,}696`$). It predicts $`\$206{,}287`$ for a house of $`1500`$ square feet with $`3`$ rooms, compared with $`\$206{,}000`$ from the noise-free model. The difference is the price of noise, and it is the same kind of error as in the revenue fit.

### Language: n-gram models

In natural language processing, sentence patterns are modeled using probabilistic frameworks. For instance, given a sequence of words, we might use an n-gram model to predict the most likely next word. The simplest case, a **bigram** model, estimates the probability of the next word given only the previous one by counting: $`P(\text{next} \mid \text{prev}) = \frac{\text{count}(\text{prev},\, \text{next})}{\text{count}(\text{prev})}`$. This is mathematically represented as a probability distribution over the vocabulary conditioned on the previous words. For the tiny corpus “the cat sat on the mat the cat ate the fish” the word “the” is followed by cat, mat, cat, fish, so
``` math
P(\text{cat} \mid \text{the}) = \tfrac{1}{2}, \qquad P(\text{mat} \mid \text{the}) = \tfrac{1}{4}, \qquad P(\text{fish} \mid \text{the}) = \tfrac{1}{4},
```
which add up to $`1`$ as probabilities must. The model predicts “cat” after “the”, and the probability of a whole sentence is the *product* of the steps: $`P(\text{the cat sat}) = P(\text{cat} \mid \text{the})\,P(\text{sat} \mid \text{cat}) = \frac{1}{2} \cdot \frac{1}{2} = \frac{1}{4}`$. A pair that was never seen, such as “the dog”, gets probability $`0`$, which is why real systems add *smoothing*, and why modern models replace counting by learned functions of the whole context. The model-building steps are the same as for any word problem: define the quantities (counts), translate (a ratio), compute, and check (the probabilities add to $`1`$).

### Route planning

In robotics, word problems translate into path planning. For example, determining the shortest route a robot must take to visit multiple points is essentially a version of the traveling salesman problem, which is solved using optimization algorithms. The modeling insight is about *size*. With $`n`$ stops there are $`\frac{(n - 1)!}{2}`$ different closed routes (fix the starting stop, order the others, and ignore the direction): $`12`$ routes for $`5`$ stops, $`181{,}440`$ for $`10`$, and $`43{,}589{,}145{,}600`$ for $`15`$. Checking every route is possible for $`8`$ stops ($`2520`$ routes) and hopeless for $`20`$ ($`6 \times 10^{16}`$ routes, which at a million routes per second would take about $`1900`$ years). So we use *heuristics*: the nearest-neighbour rule, which always travels to the closest unvisited stop, is instant but not optimal. In one random example with $`8`$ points the best tour had length $`25.79`$, found by trying all $`2520`$ routes, and nearest neighbour gave $`30.93`$, about $`20\%`$ longer. A good model tells us not only the answer but also *what can be computed at all*.

### Resources and costs: how long, how much?

Planning a training run is a work problem. A common rule of thumb says that training a model with $`N`$ parameters on $`D`$ tokens needs about $`6ND`$ floating-point operations. For $`N = 7 \times 10^9`$ and $`D = 10^{12}`$ that is $`4.2 \times 10^{22}`$ operations. If a cluster has $`256`$ GPUs, each with a peak speed of $`3 \times 10^{14}`$ operations per second used at $`40\%`$ efficiency, the cluster’s *rate* is $`256 \cdot 3\times 10^{14} \cdot 0.4 = 3.07 \times 10^{16}`$ operations per second, so the job takes $`\frac{4.2 \times 10^{22}}{3.07 \times 10^{16}} \approx 1.37 \times 10^{6}`$ seconds, or $`15.8`$ days. At $`\$2`$ per GPU-hour the cost is $`256 \cdot 379.7 \cdot 2 \approx \$194{,}000`$. Doubling the number of GPUs halves the time ($`7.9`$ days) and leaves the cost unchanged, *if* the efficiency stays at $`40\%`$, which is exactly the kind of assumption the model must state: communication overhead usually makes it fall as the cluster grows.

The same rate reasoning applies to serving. Three servers that handle $`50`$, $`30`$ and $`20`$ requests per second together handle $`100`$ requests per second, so $`1{,}200{,}000`$ requests take $`12{,}000`$ seconds, or $`3.33`$ hours; if the first server fails, the rate falls to $`50`$ and the time grows to $`6.67`$ hours. This is the work problem of the previous section with servers instead of people.

### Experiments: A/B tests

A company shows version A of a page to $`1000`$ visitors and version B to another $`1000`$. In A, $`120`$ visitors convert ($`12\%`$) and in B, $`150`$ ($`15\%`$). The absolute difference is $`3`$ percentage points and the relative lift is $`25\%`$. Is the difference real or luck? With a pooled rate $`\hat{p} = \frac{270}{2000} = 0.135`$ the statistic
``` math
z = \frac{p_B - p_A}{\sqrt{\hat{p}(1 - \hat{p})\left(\frac{1}{n_A} + \frac{1}{n_B}\right)}} = 1.963
```
is compared with the threshold $`1.96`$: the difference is called significant at the usual level if $`|z| > 1.96`$, an absolute-value inequality (Chapter 9). Here it passes by a hair, a warning that the conclusion is fragile: a few fewer conversions in B would reverse it. A model gives a number, and the modeler still has to decide how much to trust it.

### Word problems as an AI benchmark

Word problems are also a way to measure AI. Collections such as GSM8K contain thousands of grade-school problems, each with a short story and a numerical answer, and a language model is scored on whether its final answer is right. The task is exactly the six steps of Section 11.2: the model must read, identify the quantities, translate the sentences into operations, compute, and report. The most common failures are those described in this chapter: misreading which quantity is asked for, applying the wrong operation to a phrase such as “less than”, and arithmetic slips. A practical remedy is to let the model write a *program* that does the arithmetic and then run it, which is why the code in this chapter’s lab is also a model of how such systems work: the translation is done by language, the calculation by code, and a final check compares the two.

<div id="tab:concepts11">

| **Modeling idea** | **Mathematics** | **AI application** |
|:---|:---|:---|
| Linear model | $`y = b + mx`$, least squares | regression, baselines, feature weights |
| Residuals and $`R^2`$ | distance between data and model | model evaluation, overfitting checks |
| Exponential model | constant ratio | scaling of data and users, learning curves |
| Rates and work | rates add: $`\frac{1}{t_1} + \frac{1}{t_2}`$ | throughput of servers and GPUs |
| Percent and ratio | relative vs absolute change | A/B tests, metric reports |
| Counting cases | $`\frac{(n-1)!}{2}`$ routes | path planning, search space size |
| Conditional ratio | $`\frac{\text{count(prev, next)}}{\text{count(prev)}}`$ | n-gram language models |
| Constraints | inequalities, budgets | resource allocation, optimization |

Modeling ideas of Chapter 11 and where they appear in AI.

</div>

## Code Lab: Modeling and Word Problems in Python

This lab turns the chapter into running code. You need Python 3.10 or newer and NumPy. The complete scripts (`lab1_word_problems.py` to `lab4_ai_modeling.py`) and a Jupyter notebook are in the companion repository, in the folder `ch11_word_problems_modeling/`. The rule of the lab is the one of Section 11.2: *translate by hand, calculate by code, and check by a second method*. Exact fractions (`Fraction`) are used for the textbook problems so that $`\frac{15}{8}`$ stays $`\frac{15}{8}`$ and is not a rounded $`1.875`$.

### Lab 1: Word problems solved exactly

Motion and work, with the answers of Section 11.4:

    from fractions import Fraction as F

    def meeting_time(distance, v1, v2):     return F(distance) / (F(v1) + F(v2))
    def catch_up_time(gap, v_fast, v_slow): return F(gap) / (F(v_fast) - F(v_slow))
    def round_trip_speed(a, b):             return 2 * F(a) * F(b) / (F(a) + F(b))

    print(float(meeting_time(300, 50, 70)), catch_up_time(120, 80, 60), round_trip_speed(60, 40))
    # 2.5 6 48         (not 50 for the round trip: the slow leg takes more time)

    def combined_time(*times):
        rate = sum(F(1) / F(t) for t in times)         # rates add; a drain has a negative rate
        if rate <= 0:
            raise ValueError("the job never finishes")
        return 1 / rate

    print(combined_time(5, 3), combined_time(5, 3, 6), combined_time(4, -6))   # 15/8 10/7 12

Mixtures, successive percentages, break-even, and two unknowns:

    def mixture_amount(volume, conc, add_conc, target):
        # conc*V + add*x = target*(V + x)   ->   x = V (target - conc) / (add - target)
        return F(volume) * (F(target) - F(conc)) / (F(add_conc) - F(target))

    x = mixture_amount(4, F(1, 10), F(1, 2), F(1, 4))
    print(x, 4 + x, F(1, 10) * 4 + F(1, 2) * x == F(1, 4) * (4 + x))     # 12/5 32/5 True

    def percent_chain(start, changes_pct):
        values = [F(start)]
        for p in changes_pct:
            values.append(values[-1] * (1 + F(p) / 100))
        return values, (values[-1] / values[0] - 1) * 100

    vals, net = percent_chain(100, [-20, 20])
    print([str(v) for v in vals], net)                 # ['100', '80', '96'] -4
    vals, net = percent_chain(1000, [10, 10, -10])
    print([str(v) for v in vals], float(net))          # ['1000', '1100', '1210', '1089'] 8.9

    def break_even(fixed, price, unit_cost):
        return F(fixed) / (F(price) - F(unit_cost))

    print(break_even(12000, 25, 10), (25 - 10) * 1000 - 12000)      # 800 3000

    def solve_2x2(a1, b1, c1, a2, b2, c2):             # a1 x + b1 y = c1,  a2 x + b2 y = c2
        det = F(a1) * F(b2) - F(a2) * F(b1)
        if det == 0:
            raise ValueError("no unique solution")
        return (F(c1) * F(b2) - F(c2) * F(b1)) / det, (F(a1) * F(c2) - F(a2) * F(c1)) / det

    print(solve_2x2(1, 1, 100, 12, 7, 1000))           # (Fraction(60, 1), Fraction(40, 1))

### Lab 2: Fitting and comparing models

A least-squares line from the closed form of Section 11.3, $`R^2`$, and a logarithmic fit for exponential growth:

    import numpy as np

    def r_squared(y, y_hat):
        y, y_hat = np.asarray(y, float), np.asarray(y_hat, float)
        return float(1 - np.sum((y - y_hat) ** 2) / np.sum((y - y.mean()) ** 2))

    def fit_line(x, y):
        x, y = np.asarray(x, float), np.asarray(y, float)
        m = np.sum((x - x.mean()) * (y - y.mean())) / np.sum((x - x.mean()) ** 2)
        b = y.mean() - m * x.mean()
        return float(m), float(b), r_squared(y, m * x + b)

    def fit_exponential(x, y):                         # y = a g^x, by a line through ln y
        slope, intercept = np.polyfit(np.asarray(x, float), np.log(y), 1)
        a, g = float(np.exp(intercept)), float(np.exp(slope))
        return a, g, r_squared(y, a * g ** np.asarray(x, float))

    rng = np.random.default_rng(1)
    t = np.arange(12)
    revenue = 5000 + 200 * t + rng.normal(0, 100, 12)           # a linear business plus noise
    m, b, r2 = fit_line(t, revenue)
    print(f"slope {m:.1f}, intercept {b:.0f}, R^2 = {r2:.4f}")
    # slope 200.4, intercept 5021, R^2 = 0.9929
    print(bool(np.allclose([m, b], np.polyfit(t, revenue, 1))))  # True: agrees with NumPy
    res = revenue - (m * t + b)
    print(round(float(res.sum()), 6) + 0.0, round(m * 12 + b))   # 0.0 7426  (residuals add to 0)

    users = 1000 * 2.0 ** t * np.exp(rng.normal(0, 0.05, 12))   # a doubling business plus noise
    m2, b2, r2_line = fit_line(t, users)
    a, g, r2_exp = fit_exponential(t, users)
    print(f"line R^2 = {r2_line:.3f}; exponential a = {a:.0f}, growth {g:.3f}, R^2 = {r2_exp:.4f}")
    # line R^2 = 0.559; exponential a = 972, growth 2.010, R^2 = 0.9990
    print(round(m2 * 12 + b2), round(a * g ** 12), 1000 * 2 ** 12)
    # 1232150 4234427 4096000     the line forecasts a third of the truth

    x = np.arange(1, 11)                                         # extrapolation
    m3, b3, r2_3 = fit_line(x, x ** 2)
    print(f"R^2 = {r2_3:.3f}; at x = 20 the line says {m3 * 20 + b3:.0f}, the truth is {20 ** 2}")
    # R^2 = 0.950; at x = 20 the line says 198, the truth is 400

### Lab 3: Optimization, constraints, and routes

The vertex of a parabola, a projectile, and a budget problem solved by checking every case:

    import math
    import itertools
    import numpy as np

    def vertex(a, b, c):                               # of a x^2 + b x + c
        x = -b / (2 * a)
        return x, a * x ** 2 + b * x + c

    print(vertex(-2, 100, 0))                          # (25.0, 1250.0)   the 100 m fence
    grid = np.linspace(0, 50, 5001)
    areas = [w * (100 - 2 * w) for w in grid]
    print(float(grid[int(np.argmax(areas))]), max(areas))      # 25.0 1250.0  (grid search agrees)

    t_top, h_top = vertex(-4.9, 20, 1.5)
    t_land = (20 + math.sqrt(20 ** 2 + 4 * 4.9 * 1.5)) / 9.8
    print(round(t_top, 3), round(h_top, 2), round(t_land, 3))  # 2.041 21.91 4.155

    def best_purchase(budget, price_a, price_b, min_b):
        best = None
        for b in range(min_b, budget // price_b + 1):          # every allowed number of notebooks
            a = (budget - price_b * b) // price_a               # spend the rest on pens
            if a >= 0 and (best is None or a + b > best[0] + best[1]):
                best = (a, b, price_a * a + price_b * b)
        return best

    print(best_purchase(100, 3, 5, 4))                 # (26, 4, 98): 26 pens, 4 notebooks, cost 98

Route planning: how many routes there are, the best one by brute force, and a quick heuristic:

    def tour_length(points, order):
        return sum(math.dist(points[order[i]], points[order[(i + 1) 
                   for i in range(len(order)))

    def best_tour(points):                             # try every ordering that starts at point 0
        n = len(points)
        best = min(itertools.permutations(range(1, n)), key=lambda p: tour_length(points, (0,) + p))
        return (0,) + best, tour_length(points, (0,) + best)

    def nearest_neighbour(points):                     # always go to the closest unvisited point
        left, order = set(range(1, len(points))), [0]
        while left:
            nxt = min(left, key=lambda j: math.dist(points[order[-1]], points[j]))
            order.append(nxt)
            left.remove(nxt)
        return tuple(order), tour_length(points, order)

    for n in (5, 10, 15):
        print(n, f"{math.factorial(n - 1) // 2:,}")    # 5 12 | 10 181,440 | 15 43,589,145,600
    rng = np.random.default_rng(3)
    pts = [tuple(p) for p in rng.uniform(0, 10, (8, 2))]
    print(round(best_tour(pts)[1], 2), round(nearest_neighbour(pts)[1], 2))   # 25.79 30.93

### Lab 4: Modeling for AI

Regression by the normal equations, compared with NumPy’s solver:

    import numpy as np
    from collections import Counter, defaultdict

    def fit_linear_model(X, y):                        # least squares with an intercept
        A = np.column_stack([np.ones(len(X)), X])
        return np.linalg.solve(A.T @ A, A.T @ y)       # (A'A) w = A'y

    rng = np.random.default_rng(0)
    area = rng.uniform(600, 3000, 200)
    rooms = rng.integers(1, 7, 200).astype(float)
    price = 50000 + 100 * area + 2000 * rooms + rng.normal(0, 5000, 200)
    X = np.column_stack([area, rooms])
    w = fit_linear_model(X, price)
    print(np.round(w, 1))                              # [51695.6    99.7  1671.8]
    A = np.column_stack([np.ones(200), X])
    print(bool(np.allclose(w, np.linalg.lstsq(A, price, rcond=None)[0])))
    # True
    print(round(float(w @ [1, 1500, 3])), 50000 + 100 * 1500 + 2000 * 3)      # 206287 206000

A bigram language model, an A/B test, and a training-cost model:

    import math

    def bigram_model(tokens):          # P(next | prev) = count(prev, next) / count(prev)
        counts = defaultdict(Counter)
        for prev, nxt in zip(tokens, tokens[1:]):
            counts[prev][nxt] += 1
        return {p: {w: c / sum(cs.values()) for w, c in cs.items()} for p, cs in counts.items()}

    def sentence_probability(model, words):
        prob = 1.0
        for prev, nxt in zip(words, words[1:]):
            prob *= model.get(prev, {}).get(nxt, 0.0)
        return prob

    model = bigram_model("the cat sat on the mat the cat ate the fish".split())
    print(model["the"])                                # {'cat': 0.5, 'mat': 0.25, 'fish': 0.25}
    print(sentence_probability(model, ["the", "cat", "sat"]),
          sentence_probability(model, ["the", "dog"]))                       # 0.25 0.0

    def two_proportion_z(x1, n1, x2, n2):              # pooled z statistic
        p1, p2, p = x1 / n1, x2 / n2, (x1 + x2) / (n1 + n2)
        return (p2 - p1) / math.sqrt(p * (1 - p) * (1 / n1 + 1 / n2))

    z = two_proportion_z(120, 1000, 150, 1000)
    print(round(z, 3), abs(z) > 1.96)                  # 1.963 True

    def training_cost(params, tokens, gpus, peak_flops, utilization, price_per_gpu_hour):
        flops = 6 * params * tokens                    # rule of thumb: 6 N D
        hours = flops / (gpus * peak_flops * utilization) / 3600
        return hours / 24, hours * gpus * price_per_gpu_hour

    for gpus in (256, 512):
        days, dollars = training_cost(7e9, 1e12, gpus, 3e14, 0.40, 2.0)
        print(gpus, f"{days:.1f} days, ${dollars:,.0f}")
    # 256 15.8 days, $194,444      512 7.9 days, $194,444   (half the time, same cost)

> **AI Connection: What the lab shows**
>
> Each result is produced twice: by a formula or a closed-form solution, and by an independent check (a brute-force loop, NumPy’s solver, a substitution back into the story). Exact fractions keep the textbook problems exact, a grid search confirms the vertex, all $`2520`$ routes confirm the best tour, and `np.linalg.lstsq` confirms the normal equations. The same habit, *model, compute, verify*, is what separates a reliable analysis from a plausible-looking one.

### Lab exercises

1.  **(Basic)** Write `combined_time(times)` for work problems, where a negative time is a drain. Use `Fraction`. Return $`\frac{15}{8}`$ for $`[5, 3]`$ and $`12`$ for $`[4, -6]`$, and raise `ValueError` when the job never finishes.

2.  **(Applied)** Write `mixture_amount(volume, conc, add_conc, target)` and verify by substitution that $`c\,V + a\,x = t\,(V + x)`$ for hundreds of random valid inputs. Raise `ValueError` when the target is not between the two concentrations.

3.  **(Applied)** Write `percent_chain(start, changes_pct)` returning every intermediate value and the net percentage change. Show that $`+p\%`$ followed by $`-p\%`$ never returns to the start for $`p \neq 0`$.

4.  **(Applied)** Write `solve_2x2` with Cramer’s rule, exact, and verify the solutions on random systems. Make singular systems raise `ValueError`.

5.  **(Coding)** Write `fit_line(x, y)` returning the slope, the intercept, and $`R^2`$ from the formulas of Section 11.3, and compare with `np.polyfit`. Fit a line to $`y = x^2`$ on $`1, \ldots, 10`$ and measure the error at $`x = 20`$.

6.  **(Challenge)** Write `bigram_model(tokens)` and `sentence_probability(model, words)`. Check that every row of the model sums to $`1`$, and that an unseen pair gives probability $`0`$. Then add a simple smoothing of your choice and describe what it changes.

## Common Mistakes to Avoid

1.  **Starting to calculate before defining the variables.** Write down what each letter means, with its unit.

2.  **Reversing “less than”.** “$`5`$ less than $`x`$” is $`x - 5`$, not $`5 - x`$.

3.  **Confusing a rate with a total.** A price *per pack* is not a price per item, and a speed is not a distance. Check the units.

4.  **Averaging speeds (or rates) directly.** The average speed of a round trip at $`60`$ and $`40`$ mph is $`48`$, not $`50`$.

5.  **Adding percentages that should be multiplied.** $`-20\%`$ followed by $`+20\%`$ is $`-4\%`$, not $`0`$.

6.  **Mixing percent and percentage points.** $`12\% \to 15\%`$ is $`3`$ points, or $`25\%`$ in relative terms.

7.  **Solving a correct equation for the wrong question,** or leaving the answer as a bare number with no unit and no sentence.

8.  **Skipping the check.** A negative number of tickets, a combined time longer than the fastest worker, or a mixture stronger than both ingredients are all signals of a mistake.

9.  **Extrapolating far beyond the data.** A good fit certifies a model only where the data are.

10. **Using a linear model for ratios, or an exponential one for differences.** Compute the differences and the ratios first.

11. **Hiding the assumptions.** State them, then test the sensitivity of the answer to them.

## Summary

Word problems and mathematical modeling equip learners with tools to approach and solve real-world problems using mathematical reasoning. Solving a word problem is a procedure: read and identify the question, define the variables with their units, translate each sentence into an equation or inequality, solve, check against the story, and answer in a sentence. A model is built from variables, parameters, assumptions, and a purpose, and the pattern in the data suggests its family: linear for constant differences, exponential for constant ratios, quadratic for a maximum or minimum, and piecewise for thresholds. Least squares fits a line to noisy data, $`R^2`$ and the residuals judge the fit, a sensitivity analysis shows how much the answer depends on the inputs, and extrapolation beyond the data is the main source of failure. The standard problem types follow a few relations: distance $`=`$ rate $`\times`$ time (speeds add when approaching and subtract when chasing), amount $`=`$ concentration $`\times`$ volume, rates of work add, successive percentages multiply, and profit $`=`$ revenue $`-`$ cost with break-even where they are equal.

These skills are vital in artificial intelligence, where modeling helps structure problems, design algorithms, and predict outcomes. Regression is a model whose parameters are learned by least squares; an n-gram model estimates the probability of the next word as a ratio of counts; the number of routes in path planning grows like $`\frac{(n-1)!}{2}`$, which is why heuristics are needed; costs and times of training and serving are rate problems with stated assumptions; A/B tests turn percentages and an inequality into a decision; and word problems themselves are a benchmark for AI systems. Whether in simple arithmetic or complex systems, the ability to abstract and analyze situations mathematically is foundational.

### Key terms

mathematical model, modeling cycle, assumption, variable, parameter, word problem, unit, translation, system of equations; linear, exponential, quadratic, piecewise model, vertex; residual, least squares, $`R^2`$, sensitivity analysis, validation, extrapolation, overfitting; motion, rate, harmonic mean, mixture, concentration, work rate, percentage change, percentage point, fixed cost, variable cost, revenue, profit, break-even point, margin; constraint, optimization; regression, normal equations, n-gram, bigram, smoothing, traveling salesman problem, heuristic, nearest neighbour, A/B test, relative lift.

## Practice Problems and Exercises

The first three problems are the original practice problems of this chapter; the others extend them.

1.  A car rental company charges $`\$30`$ per day plus $`\$0.20`$ per mile. How much will it cost to rent a car for $`3`$ days and drive $`150`$ miles? How many miles can you drive in $`3`$ days for at most $`\$150`$?

2.  A tank can be filled by one pipe in $`4`$ hours and drained by another in $`6`$ hours. How long will it take to fill the tank if both pipes are open? How long if the drain is opened only after the first $`2`$ hours?

3.  A tech startup earns $`\$1{,}000`$ profit in its first month and increases profits by $`\$500`$ each month. What will the profit be in the 10th month, and what is the total profit over the first $`10`$ months?

4.  Translate and solve: (a) “$`7`$ less than three times a number is $`20`$”; (b) “the sum of two consecutive integers is $`57`$”.

5.  A ride costs $`\$3.50`$ plus $`\$1.80`$ per mile. Find the cost of $`12`$ miles and the greatest whole number of miles for $`\$40`$.

6.  Two trains start $`450`$ miles apart and travel toward each other at $`60`$ and $`90`$ mph. When do they meet, and when are they $`150`$ miles apart?

7.  A cyclist leaves at $`12`$ mph. A car leaves the same point $`1.5`$ hours later at $`48`$ mph. When and where does it overtake the cyclist?

8.  A cyclist climbs a hill at $`30`$ km/h and rides down the same road at $`60`$ km/h. Find the average speed.

9.  Alice can do a job in $`6`$ hours and Bob in $`12`$. How long do they take together, and how long with Carol, who needs $`3`$ hours alone?

10. How many liters of water must be added to $`6`$ L of a $`30\%`$ acid solution to make a $`20\%`$ solution?

11. How much of a $`20\%`$ and of a $`60\%`$ solution make $`10`$ L of a $`40\%`$ solution?

12. A price of $`\$80`$ is raised by $`15\%`$ and then lowered by $`15\%`$. Find the final price and the net percentage change.

13. A shirt costs $`\$45`$ after a $`25\%`$ discount. What was the original price?

14. Fixed costs are $`\$9000`$, the price is $`\$30`$ and the unit cost is $`\$12`$. Find the break-even quantity and the profit at $`800`$ units.

15. A show sells $`120`$ tickets for $`\$810`$: adult $`\$8`$, child $`\$5`$. How many of each?

16. Find the value of $`\$2000`$ invested at $`3\%`$ per year for $`5`$ years, compounded annually.

17. A farmer has $`60`$ m of fence for three sides of a rectangle against a wall. Find the dimensions of the largest pen and its area.

18. A ball has height $`h(t) = -4.9t^2 + 30t + 2`$. Find the time and height of the highest point, and when it lands.

19. With $`\$120`$, pens cost $`\$4`$ and notebooks $`\$6`$; at least $`5`$ notebooks are required. Maximize the number of items.

20. A part must be within $`0.05`$ mm of $`12`$ mm. Write this as an absolute-value inequality and as an interval.

21. Fit a line to $`(1, 3), (2, 5), (3, 8), (4, 9)`$, predict $`x = 5`$, and compute $`R^2`$.

22. Monthly sales are $`100, 200, 400, 800`$. Which model fits? Predict the sixth month. Explain why a line would be wrong.

23. A line is fitted to sales data for months $`1`$ to $`12`$ and predicts negative sales in month $`60`$. What went wrong, and what would you do?

24. For the corpus “a b a c a b b a”, find $`P(b \mid a)`$, $`P(a \mid b)`$, and the probability of the sentence “a b a”.

25. How many closed routes are there for $`8`$ stops? For $`12`$ stops? For $`20`$ stops? If a computer checks a million routes per second, how long does $`20`$ stops take?

26. An A/B test has $`200`$ conversions out of $`2000`$ for A and $`230`$ out of $`2000`$ for B. Find the absolute and relative lift and the $`z`$ statistic. Is the difference significant at $`|z| > 1.96`$?

27. Training uses $`10^9`$ parameters and $`2 \times 10^{11}`$ tokens on $`64`$ GPUs with a peak of $`3 \times 10^{14}`$ operations per second at $`35\%`$ efficiency and $`\$2.50`$ per GPU-hour. Use $`6ND`$ operations to find the time and cost.

28. Three servers handle $`40`$, $`25`$, and $`35`$ requests per second. How long do $`720{,}000`$ requests take? How long if the second server fails?

29. **Challenge.** Prove that the average speed over two equal distances at speeds $`a`$ and $`b`$ is $`\frac{2ab}{a + b}`$, and that it is at most $`\frac{a + b}{2}`$.

30. **Challenge.** Prove that a decrease by $`p\%`$ followed by an increase by $`p\%`$ always leaves a loss, for $`0 < p < 100`$, and find the percentage increase that exactly undoes a decrease of $`p\%`$.

### Answers to exercises

1.  $`30 \cdot 3 + 0.20 \cdot 150 = 90 + 30 = \$120`$. From $`90 + 0.2m \le 150`$: $`m \le 300`$ miles.

2.  Net rate $`\frac{1}{4} - \frac{1}{6} = \frac{1}{12}`$, so $`12`$ hours. If the drain opens after $`2`$ hours the first pipe has filled $`\frac{2}{4} = \frac{1}{2}`$; the remaining half at the rate $`\frac{1}{12}`$ takes $`6`$ hours, total $`8`$ hours.

3.  The profits form an arithmetic sequence: $`a_{10} = 1000 + 9 \cdot 500 = \$5500`$ and $`S_{10} = \frac{10}{2}(1000 + 5500) = \$32{,}500`$.

4.  \(a\) $`3x - 7 = 20`$, so $`x = 9`$. (b) $`x + (x + 1) = 57`$, so $`x = 28`$: the integers are $`28`$ and $`29`$.

5.  $`3.5 + 1.8 \cdot 12 = \$25.10`$. From $`3.5 + 1.8m \le 40`$: $`m \le 20.28`$, so $`20`$ miles.

6.  They approach at $`60 + 90 = 150`$ mph: they meet after $`\frac{450}{150} = 3`$ hours. They are $`150`$ miles apart when $`150t = 300`$, that is after $`2`$ hours, and again when $`150t = 600`$, after $`4`$ hours (after passing each other).

7.  When the car starts the cyclist is $`12 \cdot 1.5 = 18`$ miles ahead, and the car gains $`48 - 12 = 36`$ mph, so it takes $`\frac{18}{36} = 0.5`$ hour, at a distance of $`48 \cdot 0.5 = 24`$ miles (the cyclist has ridden $`2`$ hours: $`12 \cdot 2 = 24`$).

8.  The average over equal distances is the harmonic mean $`\frac{2 \cdot 30 \cdot 60}{30 + 60} = 40`$ km/h (not $`45`$).

9.  The rates are $`\frac{1}{6} + \frac{1}{12} = \frac{1}{4}`$, so $`4`$ hours. With Carol: $`\frac{1}{6} + \frac{1}{12} + \frac{1}{3} = \frac{7}{12}`$, so $`\frac{12}{7} \approx 1.71`$ hours.

10. The acid is conserved: $`0.3 \cdot 6 = 0.2\,(6 + x)`$, so $`1.8 = 1.2 + 0.2x`$ and $`x = 3`$ liters.

11. $`x + y = 10`$ and $`0.2x + 0.6y = 4`$ give $`2 + 0.4y = 4`$, so $`5`$ L of each.

12. $`80 \cdot 1.15 = 92`$, then $`92 \cdot 0.85 = \$78.20`$. The net change is $`1.15 \cdot 0.85 - 1 = -2.25\%`$.

13. $`\frac{45}{0.75} = \$60`$.

14. Break-even $`\frac{9000}{30 - 12} = 500`$ units. At $`800`$ units the profit is $`18 \cdot 800 - 9000 = \$5400`$.

15. $`a + c = 120`$ and $`8a + 5c = 810`$ give $`3a + 600 = 810`$, so $`a = 70`$ adults and $`c = 50`$ children (check: $`560 + 250 = 810`$).

16. $`2000 \cdot 1.03^5 \approx \$2318.55`$.

17. $`A(w) = w(60 - 2w)`$ has its vertex at $`w = 15`$: the pen is $`15`$ m by $`30`$ m and its area is $`450`$ m$`^2`$.

18. The vertex is at $`t = \frac{30}{9.8} \approx 3.06`$ s, where $`h = 2 + \frac{900}{19.6} \approx 47.92`$ m. It lands at $`t = \frac{30 + \sqrt{900 + 4 \cdot 4.9 \cdot 2}}{9.8} \approx 6.19`$ s.

19. With $`n`$ notebooks the pens number $`\lfloor\frac{120 - 6n}{4}\rfloor`$. For $`n = 5`$: $`22`$ pens, total $`27`$ items costing $`\$118`$; for $`n = 6`$: $`21`$ pens, $`27`$ items costing $`\$120`$; larger $`n`$ gives fewer items. The maximum is $`27`$ items.

20. $`|x - 12| \le 0.05`$, that is $`11.95 \le x \le 12.05`$.

21. $`m = 2.1`$, $`b = 1`$, so $`y = 2.1x + 1`$; at $`x = 5`$: $`11.5`$. The residuals are $`-0.1, -0.2, 0.7, -0.4`$, the residual sum of squares is $`0.70`$, the total is $`22.75`$, and $`R^2 \approx 0.969`$.

22. The ratios are $`2, 2, 2`$, so the model is exponential, $`100 \cdot 2^{n-1}`$, and the sixth month is $`3200`$. The differences $`100, 200, 400`$ are not constant, so a line fits poorly, and it would underestimate later months by a large factor.

23. The assumption of a constant trend failed outside the data range (extrapolation): sales cannot be negative, so the line cannot hold for $`60`$ months. Use a model that respects the constraints (for instance a growth curve that levels off), validate it on later data, and shorten the forecast horizon.

24. The pairs are $`(a,b), (b,a), (a,c), (c,a), (a,b), (b,b), (b,a)`$. After $`a`$: $`b, c, b`$, so $`P(b \mid a) = \frac{2}{3}`$. After $`b`$: $`a, b, a`$, so $`P(a \mid b) = \frac{2}{3}`$. The sentence “a b a” has probability $`\frac{2}{3} \cdot \frac{2}{3} = \frac{4}{9}`$.

25. $`\frac{7!}{2} = 2520`$; $`\frac{11!}{2} = 19{,}958{,}400`$; $`\frac{19!}{2} \approx 6.08 \times 10^{16}`$ routes. At $`10^6`$ routes per second the last takes $`6.08 \times 10^{10}`$ seconds, about $`1930`$ years.

26. The rates are $`10\%`$ and $`11.5\%`$: the absolute lift is $`1.5`$ percentage points and the relative lift is $`15\%`$. The pooled rate is $`\frac{430}{4000} = 0.1075`$ and $`z = \frac{0.015}{\sqrt{0.1075 \cdot 0.8925 \cdot \frac{2}{2000}}} \approx 1.53`$. Since $`|z| < 1.96`$ the difference is not significant.

27. $`6ND = 1.2 \times 10^{21}`$ operations. The rate is $`64 \cdot 3\times 10^{14} \cdot 0.35 = 6.72 \times 10^{15}`$ per second, so the time is $`1.79 \times 10^{5}`$ s $`\approx 49.6`$ hours $`\approx 2.07`$ days, and the cost is $`49.6 \cdot 64 \cdot 2.5 \approx \$7940`$.

28. Together $`100`$ requests per second: $`\frac{720000}{100} = 7200`$ s $`= 2`$ hours. Without the second server the rate is $`40 + 35 = 75`$ requests per second, so $`\frac{720000}{75} = 9600`$ s $`\approx 2.67`$ hours.

29. Let the distance one way be $`D`$. The times are $`\frac{D}{a}`$ and $`\frac{D}{b}`$, total distance $`2D`$, so the average speed is $`\frac{2D}{D/a + D/b} = \frac{2}{1/a + 1/b} = \frac{2ab}{a + b}`$. It is at most $`\frac{a + b}{2}`$ because $`\frac{2ab}{a + b} \le \frac{a + b}{2} \iff 4ab \le (a + b)^2 \iff 0 \le (a - b)^2`$, with equality only when $`a = b`$.

30. With $`q = \frac{p}{100}`$, a decrease then an increase gives $`(1 - q)(1 + q) = 1 - q^2 < 1`$ for $`q \ne 0`$, a loss of $`q^2`$. The increase that exactly undoes a decrease of $`p\%`$ is $`\frac{1}{1 - q} - 1 = \frac{q}{1 - q}`$, which is $`25\%`$ for $`p = 20`$.

## References

- Blitzer, R. (2017). *Algebra and Trigonometry*. Pearson.

- COMAP. (2019). *For All Practical Purposes: Mathematical Literacy in Today’s World*. W.H. Freeman.

- Giordano, F. R., Weir, M. D., & Fox, W. P. (2013). *A First Course in Mathematical Modeling*. Brooks Cole.

- Pólya, G. (1945). *How to Solve It*. Princeton University Press.

- Hastie, T., Tibshirani, R., and Friedman, J. (2009). *The Elements of Statistical Learning*, 2nd ed. Springer.

- Jurafsky, D., and Martin, J. H. (2024). *Speech and Language Processing*, 3rd ed. draft. Stanford University.

- Applegate, D. L., Bixby, R. E., Chvátal, V., and Cook, W. J. (2006). *The Traveling Salesman Problem: A Computational Study*. Princeton University Press.

- Cobbe, K., et al. (2021). Training verifiers to solve math word problems. *arXiv:2110.14168*.

- Kaplan, J., et al. (2020). Scaling laws for neural language models. *arXiv:2001.08361*.

- Harris, C. R., et al. (2020). Array programming with NumPy. *Nature*, 585, 357–362.

# Key Results at a Glance

This appendix collects the main definitions, rules, and formulas of Chapters 1–11 in one place, in the order of the chapters. It is a reminder, not a replacement for the explanations: each entry names the chapter where it is developed, and the conditions under which a rule holds are part of the rule.

## Chapter 1: Numbers, Sets, and Logic

- **Number systems:** $`\mathbb{N} \subset \mathbb{Z} \subset \mathbb{Q} \subset \mathbb{R} \subset \mathbb{C}`$. A rational number has a terminating or repeating decimal expansion; an irrational number has neither.

- **Counting sets:** $`|A \cup B| = |A| + |B| - |A \cap B|`$, $`|A \times B| = |A|\,|B|`$, $`|\mathcal{P}(A)| = 2^{|A|}`$.

- **De Morgan’s laws:** $`\lnot(p \land q) \equiv \lnot p \lor \lnot q`$ and $`\lnot(p \lor q) \equiv \lnot p \land \lnot q`$.

- **Implication:** $`p \to q \equiv \lnot p \lor q`$. The contrapositive $`\lnot q \to \lnot p`$ is equivalent to $`p \to q`$; the converse $`q \to p`$ is *not*.

- **Quantifiers:** $`\lnot\,\forall x\, P(x) \equiv \exists x\, \lnot P(x)`$ and $`\lnot\,\exists x\, P(x) \equiv \forall x\, \lnot P(x)`$.

- **Complex numbers:** $`z = a + bi`$, $`i^2 = -1`$, $`|z| = \sqrt{a^2 + b^2}`$.

- **Floating point:** `float64` has a machine epsilon of about $`2.2 \times 10^{-16}`$; never test floating-point numbers for equality with `==`.

## Chapter 2: Arithmetic and Order of Operations

- **Order of operations:** parentheses, exponents, then multiplication and division (left to right), then addition and subtraction (left to right). Unary minus binds more loosely than the exponent: $`-3^2 = -9`$.

- **Division with remainder:** $`a = bq + r`$ with $`0 \le r < b`$.

- **Exponents:** $`a^m a^n = a^{m+n}`$, $`\dfrac{a^m}{a^n} = a^{m-n}`$, $`(a^m)^n = a^{mn}`$, $`a^{-n} = \dfrac{1}{a^n}`$, $`a^0 = 1`$ for $`a \ne 0`$.

- **Logarithms** ($`x, y > 0`$): $`\log_b(xy) = \log_b x + \log_b y`$, $`\log_b\dfrac{x}{y} = \log_b x - \log_b y`$, $`\log_b x^k = k \log_b x`$, $`\log_b x = \dfrac{\ln x}{\ln b}`$.

- **Softmax:** $`\operatorname{softmax}(z)_i = \dfrac{e^{z_i}}{\sum_j e^{z_j}}`$. For stability subtract $`m = \max_j z_j`$ from every $`z_i`$; the result is unchanged.

- **Log-sum-exp:** $`\log \sum_i e^{z_i} = m + \log \sum_i e^{z_i - m}`$.

- **Products of many probabilities underflow;** add logarithms instead.

## Chapter 3: Fractions, Decimals, and Percents

- **Fractions:** $`\dfrac{a}{b} + \dfrac{c}{d} = \dfrac{ad + bc}{bd}`$, $`\dfrac{a}{b} \cdot \dfrac{c}{d} = \dfrac{ac}{bd}`$, $`\dfrac{a}{b} \div \dfrac{c}{d} = \dfrac{ad}{bc}`$.

- **Lowest terms:** divide numerator and denominator by $`\gcd(a,b)`$; $`\operatorname{lcm}(a,b) = \dfrac{ab}{\gcd(a,b)}`$.

- **Percent change:** $`\dfrac{\text{new} - \text{old}}{\text{old}} \times 100\%`$. Successive changes of $`r_1`$ and $`r_2`$ multiply: the total factor is $`(1 + r_1)(1 + r_2)`$, not $`1 + r_1 + r_2`$.

- **Percentage points** measure the difference between two percentages; percent measures a relative change.

- **Classification metrics:**
  ``` math
  \text{accuracy} = \frac{TP + TN}{TP + TN + FP + FN}, \quad
    \text{precision} = \frac{TP}{TP + FP}, \quad
    \text{recall} = \frac{TP}{TP + FN},
  ```
  ``` math
  F_1 = \frac{2PR}{P + R}, \qquad \text{specificity} = \frac{TN}{TN + FP}.
  ```

- **Min–max scaling:** $`x' = \dfrac{x - x_{\min}}{x_{\max} - x_{\min}}`$.

- **Laplace (add-one) smoothing:** add one imaginary occurrence of every outcome before dividing by the total.

- **Rounding:** round half to even is the default in Python; compare floats with a tolerance, not with equality.

## Chapter 4: Ratios and Proportions

- **Proportion:** $`\dfrac{a}{b} = \dfrac{c}{d} \iff ad = bc`$ (cross-multiplication, $`b, d \ne 0`$).

- **Direct proportion:** $`y = kx`$, so $`y/x`$ is constant. **Inverse proportion:** $`y = k/x`$, so $`xy`$ is constant.

- **Odds and probability:** $`\text{odds} = \dfrac{p}{1 - p}`$, $`p = \dfrac{\text{odds}}{1 + \text{odds}}`$, $`\operatorname{logit}(p) = \ln\dfrac{p}{1 - p}`$.

- **Disparate impact ratio:** $`\dfrac{\text{selection rate of a group}}{\text{selection rate of the reference group}}`$; the four-fifths rule flags values below $`0.8`$.

- **Signal-to-noise ratio in decibels:** $`10 \log_{10}\dfrac{P_{\text{signal}}}{P_{\text{noise}}}`$ for powers; $`20 \log_{10}\dfrac{A_{\text{signal}}}{A_{\text{noise}}}`$ for amplitudes.

- **Dimensional analysis:** multiply by conversion factors equal to $`1`$ so that unwanted units cancel.

- **Scaling a vector** preserves ratios between its entries; *shifting* it does not.

## Chapter 5: Basic Algebra and Equations

- **Linear equation:** $`ax + b = 0 \Rightarrow x = -b/a`$ for $`a \ne 0`$. Do the same operation to both sides.

- **Two equations, two unknowns:** for $`ax + by = e`$, $`cx + dy = f`$ with $`\det A = ad - bc \ne 0`$:
  ``` math
  x = \frac{ed - bf}{\det A}, \qquad y = \frac{af - ec}{\det A} \qquad \text{(Cramer's rule).}
  ```
  If $`\det A = 0`$ the lines are parallel or identical.

- **Quadratic formula:** for $`ax^2 + bx + c = 0`$, $`x = \dfrac{-b \pm \sqrt{b^2 - 4ac}}{2a}`$. The discriminant $`\Delta = b^2 - 4ac`$ is positive, zero, or negative for two, one, or no real roots.

- **Vertex and Vieta:** the vertex is at $`x = -\dfrac{b}{2a}`$; the roots satisfy $`x_1 + x_2 = -\dfrac{b}{a}`$ and $`x_1 x_2 = \dfrac{c}{a}`$.

- **Zero-product rule:** $`uv = 0 \Rightarrow u = 0`$ or $`v = 0`$.

- **Gradient descent step:** $`x \leftarrow x - \eta f'(x)`$ with learning rate $`\eta > 0`$.

## Chapter 6: Functions and Graphs

- **Composition:** $`(f \circ g)(x) = f(g(x))`$; in general $`f \circ g \ne g \circ f`$.

- **Inverse:** $`f^{-1}(f(x)) = x`$; it exists when $`f`$ is one-to-one (passes the horizontal line test).

- **Slope and average rate of change:** $`\dfrac{f(x_2) - f(x_1)}{x_2 - x_1}`$.

- **Transformations:** $`f(x - h) + k`$ shifts right by $`h`$ and up by $`k`$; $`a f(x)`$ stretches vertically (reflects if $`a < 0`$); $`f(bx)`$ compresses horizontally by the factor $`b`$.

- **Sigmoid and logit:** $`\sigma(x) = \dfrac{1}{1 + e^{-x}}`$, and $`\operatorname{logit}(p) = \ln\dfrac{p}{1 - p}`$ is its inverse.

- **ReLU and leaky ReLU:** $`\max(0, x)`$ and $`\max(\alpha x, x)`$ with a small $`\alpha > 0`$.

- **Sine waves:** $`A \sin(\omega x + \varphi)`$ has amplitude $`|A|`$ and period $`2\pi/\omega`$.

- **Softmax with temperature:** $`\operatorname{softmax}(z/T)`$; small $`T`$ sharpens the distribution, large $`T`$ flattens it.

## Chapter 7: Basic Algebraic Manipulations

- **Special products:** $`(a \pm b)^2 = a^2 \pm 2ab + b^2`$, $`(a - b)(a + b) = a^2 - b^2`$.

- **Cubes:** $`a^3 \pm b^3 = (a \pm b)(a^2 \mp ab + b^2)`$.

- **Binomial theorem:** $`(a + b)^n = \sum_{k=0}^{n} \binom{n}{k} a^{n-k} b^k`$; the coefficients form Pascal’s triangle.

- **Completing the square:** $`x^2 + bx = \left(x + \tfrac{b}{2}\right)^2 - \tfrac{b^2}{4}`$.

- **Variance identity:** $`\operatorname{Var}(x) = \overline{x^2} - \bar{x}^{\,2}`$ (mean of squares minus square of the mean); in code prefer a numerically stable method such as Welford’s algorithm.

- **Softplus:** $`\ln(1 + e^x)`$, a smooth version of ReLU.

- **Check every solution** of an equation involving radicals or rational expressions: extraneous solutions are possible.

## Chapter 8: Coordinate Systems and Graphs

- **Distances between $`P = (x_1, y_1)`$ and $`Q = (x_2, y_2)`$:**
  ``` math
  d_2 = \sqrt{(x_2 - x_1)^2 + (y_2 - y_1)^2}, \quad d_1 = |x_2 - x_1| + |y_2 - y_1|, \quad d_\infty = \max(|x_2 - x_1|, |y_2 - y_1|),
  ```
  and the Minkowski distance $`\left(\sum_i |q_i - p_i|^p\right)^{1/p}`$ contains all three ($`p = 2, 1, \infty`$).

- **Midpoint and interpolation:** $`\left(\frac{x_1 + x_2}{2}, \frac{y_1 + y_2}{2}\right)`$; the point $`(1 - t)P + tQ`$ moves from $`P`$ to $`Q`$ as $`t`$ goes from $`0`$ to $`1`$.

- **Lines:** $`y = mx + b`$, $`y - y_1 = m(x - x_1)`$, $`Ax + By = C`$. Parallel: $`m_1 = m_2`$. Perpendicular: $`m_1 m_2 = -1`$.

- **Distance from $`(x_0, y_0)`$ to $`Ax + By + C = 0`$:** $`\dfrac{|Ax_0 + By_0 + C|}{\sqrt{A^2 + B^2}}`$.

- **Circle and ellipse:** $`(x - h)^2 + (y - k)^2 = r^2`$ and $`\dfrac{x^2}{a^2} + \dfrac{y^2}{b^2} = 1`$.

- **Shoelace formula:** area of a polygon with vertices $`(x_i, y_i)`$ in order is $`\frac{1}{2}\left|\sum_i (x_i y_{i+1} - x_{i+1} y_i)\right|`$.

- **Polar coordinates:** $`x = r\cos\theta`$, $`y = r\sin\theta`$, $`r = \sqrt{x^2 + y^2}`$, $`\theta = \operatorname{atan2}(y, x)`$.

- **Intersection over union:** $`\mathrm{IoU} = \dfrac{\text{area of overlap}}{\text{area of union}}`$.

## Chapter 9: Inequalities and Absolute Values

- **Multiplying or dividing by a negative number reverses an inequality.**

- **Absolute value:** $`|x| < a \iff -a < x < a`$ and $`|x| > a \iff x < -a \text{ or } x > a`$ (for $`a > 0`$); $`|ab| = |a||b|`$.

- **Triangle inequalities:** $`|a + b| \le |a| + |b|`$ and $`\big||a| - |b|\big| \le |a - b|`$.

- **Cauchy–Schwarz:** $`|u \cdot v| \le \|u\|\,\|v\|`$, hence $`\cos\theta = \dfrac{u \cdot v}{\|u\|\,\|v\|} \in [-1, 1]`$.

- **Means of positive numbers:** $`\text{HM} \le \text{GM} \le \text{AM}`$, i.e. $`\dfrac{2ab}{a + b} \le \sqrt{ab} \le \dfrac{a + b}{2}`$, with equality only when $`a = b`$.

- **Losses:** $`L_2 = e^2`$ (or $`\frac{1}{2}e^2`$), $`L_1 = |e|`$, Huber $`L_\delta(e) = \begin{cases} \frac{1}{2}e^2 & |e| \le \delta \\ \delta(|e| - \frac{1}{2}\delta) & |e| > \delta. \end{cases}`$

- **Soft thresholding (lasso):** $`S_\lambda(x) = \operatorname{sign}(x)\max(|x| - \lambda, 0)`$.

- **Clipping:** $`\operatorname{clip}(x, a, b) = \min(\max(x, a), b)`$.

- **Half-planes:** test a point not on the boundary line; the feasible region of a linear program has its optimum at a corner point.

## Chapter 10: Sequences and Series

- **Arithmetic sequence:** $`a_n = a_1 + (n - 1)d`$, $`S_n = \dfrac{n(a_1 + a_n)}{2} = \dfrac{n\,(2a_1 + (n - 1)d)}{2}`$; in particular $`1 + 2 + \cdots + n = \dfrac{n(n + 1)}{2}`$.

- **Geometric sequence:** $`a_n = a_1 r^{n-1}`$, $`S_n = a_1\dfrac{1 - r^n}{1 - r}`$ for $`r \ne 1`$.

- **Infinite geometric series:** $`\sum_{k=0}^{\infty} a r^k = \dfrac{a}{1 - r}`$ if $`|r| < 1`$, and diverges if $`|r| \ge 1`$ (for $`a \ne 0`$).

- **Compound interest:** $`A = P\left(1 + \dfrac{r}{m}\right)^{mt}`$. **Loan payment:** $`P = \dfrac{L\,i}{1 - (1 + i)^{-n}}`$ for a loan $`L`$, periodic rate $`i`$, and $`n`$ payments.

- **Divergence test:** if $`a_n \not\to 0`$, then $`\sum a_n`$ diverges. The converse is false: $`\sum 1/n`$ diverges although $`1/n \to 0`$.

- **$`p`$-series:** $`\sum 1/n^p`$ converges if and only if $`p > 1`$.

- **Ratio test:** let $`\rho = \lim |a_{n+1}/a_n|`$. The series converges if $`\rho < 1`$, diverges if $`\rho > 1`$, and the test is inconclusive if $`\rho = 1`$.

- **Alternating series test:** if $`b_n \downarrow 0`$, then $`\sum (-1)^n b_n`$ converges.

- **Telescoping:** $`\sum_{k=1}^{n} (b_k - b_{k+1}) = b_1 - b_{n+1}`$.

- **Discounted return:** a constant reward $`r`$ with discount $`\gamma \in [0, 1)`$ is worth $`\dfrac{r}{1 - \gamma}`$; the effective horizon is about $`\dfrac{1}{1 - \gamma}`$ steps.

- **Gradient descent on $`\frac{1}{2}\lambda x^2`$** converges if and only if $`0 < \eta < \dfrac{2}{\lambda}`$.

- **Robbins–Monro conditions:** $`\sum \eta_t = \infty`$ and $`\sum \eta_t^2 < \infty`$.

- **Exponential moving average:** $`m_t = \beta m_{t-1} + (1 - \beta)x_t`$; the bias-corrected value is $`\hat{m}_t = \dfrac{m_t}{1 - \beta^t}`$.

- **Sinusoidal positional encoding:** frequencies $`\omega_i = 10000^{-2i/d}`$, a geometric sequence in $`i`$.

## Chapter 11: Word Problems and Mathematical Modeling

- **Six steps:** read, define variables, translate to equations, solve, check, answer in words with units.

- **Motion:** $`d = vt`$. For two equal distances at speeds $`v_1`$ and $`v_2`$ the average speed is the harmonic mean $`\dfrac{2v_1 v_2}{v_1 + v_2}`$, not $`\dfrac{v_1 + v_2}{2}`$.

- **Mixtures:** $`\sum_i (\text{amount}_i \times \text{concentration}_i) = \text{total amount} \times \text{final concentration}`$.

- **Work:** rates add: $`\dfrac{1}{t} = \dfrac{1}{t_1} + \dfrac{1}{t_2}`$.

- **Business:** profit $`=`$ revenue $`-`$ cost; break-even quantity $`Q = \dfrac{F}{p - v}`$ for fixed cost $`F`$, price $`p`$, and variable cost $`v`$ per unit.

- **Models:** linear $`y = mx + b`$; exponential $`y = ab^x`$; quadratic $`y = ax^2 + bx + c`$.

- **Goodness of fit:** $`R^2 = 1 - \dfrac{\sum_i (y_i - \hat{y}_i)^2}{\sum_i (y_i - \bar{y})^2}`$. A high $`R^2`$ does not justify extrapolating far beyond the data.

- **Least squares (normal equations):** $`(X^{\top}X)\,\beta = X^{\top}y`$.

- **Counting routes:** a round trip through $`n`$ cities has $`\dfrac{(n - 1)!}{2}`$ distinct routes.

- **A/B test:** relative lift $`= \dfrac{p_B - p_A}{p_A}`$; two-proportion $`z = \dfrac{p_B - p_A}{\sqrt{\hat{p}(1 - \hat{p})\left(\frac{1}{n_A} + \frac{1}{n_B}\right)}}`$ with $`\hat{p}`$ the pooled rate.

# Notation and Symbols

The table lists the symbols used in the book, with the chapter where each is first needed. A few symbols are reused for different quantities in different chapters (for example $`\gamma`$ and $`\lambda`$); the meaning given in the table is the one used in the cited chapter.

| **Symbol** | **Meaning** | **Ch.** |
|:---|:---|---:|
| $`\mathbb{N}, \mathbb{Z}, \mathbb{Q}, \mathbb{R}, \mathbb{C}`$ | natural, integer, rational, real, and complex numbers | 1 |
| $`\in,\ \notin`$ | is an element of, is not an element of | 1 |
| $`\subseteq,\ \subset`$ | subset (possibly equal), proper subset | 1 |
| $`\emptyset`$ | the empty set | 1 |
| $`|A|`$ | number of elements of the set $`A`$ (cardinality) | 1 |
| $`\cup,\ \cap,\ \setminus`$ | union, intersection, set difference | 1 |
| $`A^{c}`$ | complement of $`A`$ | 1 |
| $`\mathcal{P}(A)`$ | power set of $`A`$ | 1 |
| $`A \times B`$ | Cartesian product | 1 |
| $`\lnot,\ \land,\ \lor`$ | not, and, or | 1 |
| $`\to,\ \iff,\ \equiv`$ | implies, if and only if, logically equivalent | 1 |
| $`\forall,\ \exists`$ | for all, there exists | 1 |
| $`f : A \to B`$ | a function from $`A`$ to $`B`$ | 1 |
| $`|x|`$ | absolute value of $`x`$ (distance from $`0`$); modulus $`|z|`$ of a complex number | 1, 9 |
| $`[a, b],\ (a, b)`$ | closed and open intervals | 1, 9 |
| $`\infty`$ | infinity (not a number) | 1 |
| $`\varepsilon`$ | a small positive tolerance or error bound | 1, 10 |
| $`a \bmod b`$ | remainder of $`a`$ divided by $`b`$ | 2 |
| $`\log_b x,\ \ln x`$ | logarithm to base $`b`$, natural logarithm | 2 |
| $`e`$ | Euler’s number, about $`2.71828`$ | 2 |
| $`n!`$ | factorial, $`n(n - 1)\cdots 1`$ | 2 |
| $`\gcd,\ \operatorname{lcm}`$ | greatest common divisor, least common multiple | 3 |
| $`\%`$ | percent, one hundredth | 3 |
| $`TP, FP, TN, FN`$ | true/false positives and negatives | 3 |
| $`P,\ R,\ F_1`$ | precision, recall, and their harmonic mean | 3 |
| $`a : b`$ | ratio of $`a`$ to $`b`$ | 4 |
| $`k`$ | constant of proportionality | 4 |
| $`p`$ | a probability (Ch. 4); a norm or exponent parameter (Ch. 8, 10) | 4, 8, 10 |
| $`\operatorname{logit}`$ | log-odds function $`\ln\frac{p}{1 - p}`$ | 4 |
| $`x,\ y,\ t`$ | variables | 5 |
| $`a,\ b,\ c`$ | coefficients of a polynomial | 5 |
| $`\Delta`$ | discriminant $`b^2 - 4ac`$ of a quadratic | 5 |
| $`\det A`$ | determinant of a matrix | 5 |
| $`\eta`$ | learning rate (step size) | 5, 10 |
| $`f'(w)`$ | derivative of $`f`$, the slope used in a gradient-descent step | 5 |
| $`f \circ g`$ | composition of functions | 6 |
| $`f^{-1}`$ | inverse function | 6 |
| $`\sigma`$ | sigmoid function | 6 |
| $`A,\ \omega,\ \varphi`$ | amplitude, angular frequency, phase of a sine wave | 6 |
| $`T`$ | temperature (softmax) | 6 |
| $`\binom{n}{k}`$ | binomial coefficient, “$`n`$ choose $`k`$” | 7 |
| $`\bar{x},\ s^2`$ | sample mean, sample variance | 7 |
| $`(x, y)`$ | point in the plane | 8 |
| $`d(P, Q)`$ | distance between points | 8 |
| $`m`$ | slope of a line | 8 |
| $`r,\ \theta`$ | polar coordinates: radius and angle | 8 |
| $`(h, k)`$ | center of a circle or vertex of a parabola | 5, 6, 8 |
| $`\mathrm{IoU}`$ | intersection over union | 8 |
| $`u \cdot v,\ \|u\|`$ | dot product, length (Euclidean norm) of a vector | 9 |
| $`\delta`$ | threshold of the Huber loss | 9 |
| $`\lambda`$ | regularization strength (Ch. 9) or curvature of a quadratic (Ch. 10) | 9, 10 |
| $`\mathrm{AM},\ \mathrm{GM},\ \mathrm{HM}`$ | arithmetic, geometric, harmonic mean | 9 |
| $`(a_n)`$ | a sequence; $`a_n`$ is its $`n`$th term | 10 |
| $`a_1,\ d,\ r`$ | first term, common difference, common ratio | 10 |
| $`S_n,\ \sum`$ | $`n`$th partial sum, sigma (sum) notation | 10 |
| $`\lim_{n \to \infty}`$ | limit as $`n`$ grows without bound | 10 |
| $`\rho`$ | limit used in the ratio test | 10 |
| $`\gamma`$ | discount factor (Ch. 10, 11) or decay factor (Ch. 2) | 2, 10 |
| $`\beta`$ | decay rate of a moving average (Ch. 10) or regression coefficients (Ch. 11) | 10, 11 |
| $`\hat{m}_t`$ | bias-corrected moving average | 10 |
| $`R^2`$ | coefficient of determination | 11 |
| $`\hat{y},\ \bar{y}`$ | predicted value, mean of the observed values | 11 |
| $`X,\ \beta`$ | design matrix and parameter vector of a regression | 11 |
| $`F,\ v,\ p`$ | fixed cost, variable cost, price (break-even model) | 11 |
| $`\hat{p}`$ | estimated proportion | 11 |

## The Greek alphabet

<div class="center">

|  |  |  |  |  |  |  |  |
|:---|:---|:---|:---|:---|:---|:---|:---|
| $`\alpha`$ alpha | $`\beta`$ beta | $`\gamma`$ gamma | $`\delta`$ delta | $`\varepsilon`$ epsilon | $`\theta`$ theta | $`\lambda`$ lambda | $`\mu`$ mu |
| $`\eta`$ eta | $`\rho`$ rho | $`\sigma`$ sigma | $`\tau`$ tau | $`\varphi`$ phi | $`\omega`$ omega | $`\Delta`$ Delta | $`\Sigma`$ Sigma |

</div>

# Python Setup and the Companion Repository

Every chapter ends with a Code Lab. This appendix explains how to run the code and where to find it.

## Setting up

You need Python 3.10 or newer and a few packages: NumPy, Matplotlib, SymPy, Jupyter, and (for the automated checks) pytest. In a terminal:

    git clone https://github.com/samansiadati/Essential-Mathematics-for-AI.git
    cd Essential-Mathematics-for-AI
    python -m venv .venv
    source .venv/bin/activate          # Windows: .venv\Scripts\activate
    pip install numpy matplotlib sympy jupyter pytest

Each lab is a plain Python script that prints its results, so it can be run directly, for example `python ch10_sequences_and_series/lab1_sequences.py`. The notebooks (`.ipynb`) contain the same labs as runnable cells, for use with `jupyter notebook`.

## What each chapter folder contains

<div class="center">

| **File** | **Purpose** |
|:---|:---|
| `lab1_*.py` …`lab4_*.py` | the four labs of the chapter’s Code Lab, runnable as printed in the book |
| `chNN_notebook.ipynb` | the labs as a Jupyter notebook |
| `exercises.py` | the coding exercises as stubs for you to complete |
| `solutions.py` | worked solutions to the coding exercises |
| `README.md` | how to run the chapter’s files |
| `tests/test_chNN.py` | tests that check your solutions against known results |

</div>

A good routine is: read a section, run the matching lab, change a number and predict the result before you run it, and only then open `solutions.py`. Run `pytest` from the repository root to check your own solutions.

## Chapters, topics, and AI connections

The folder of Chapter $`N`$ begins with `chNN_`. The last column lists the boxed **AI Connection** topics of each chapter.

| **Ch.** | **Chapter** | **AI connections in the chapter** |
|---:|:---|:---|
|  | Numbers, Sets, and Logic | numerical precision in deep learning; feature selection and combinatorial explosion; a model is a function; the XOR problem |
| 2 | Arithmetic and Order of Operations | laws that fail in floating point; negatives in gradient descent; underflow and log-probabilities; softmax |
| 3 | Fractions, Decimals, and Percents | micro versus macro averaging; float formats and rounding in training; why $`97\%`$ accuracy is not always impressive |
| 4 | Ratios and Proportions | scaling versus shifting a vector; the base rate; odds and fairness ratios; compute scaling rules |
| 5 | Basic Algebra and Equations | polynomial features; decision boundaries; ensemble weights as a system of equations; a quadratic loss and gradient descent |
| 6 | Functions and Graphs | a network as a composition; sigmoid and logit; graphs as debugging tools; transformations in AI formulas |
| 7 | Basic Algebraic Manipulations | factored forms in probability; inequalities as decision rules and constraints |
| 8 | Coordinate Systems and Graphs | distances and $`k`$-nearest neighbors; mixup; bounding boxes and IoU; the curse of dimensionality |
| 9 | Inequalities and Absolute Values | why cosine similarity lies in $`[-1, 1]`$; the F1 score; L1, L2, and Huber losses; lasso |
| 10 | Sequences and Series | recurrent networks as recursive sequences; why attention is quadratic; search-space growth; series as function evaluation; Adam and geometric series |
| 11 | Word Problems and Mathematical Modeling | a model is a function with parameters; regression; language models; routing; training-cost and A/B models |

## Where to go next

This book covered the foundations that every later topic uses. The usual next steps, in the order most learners find natural, are:

- **Linear algebra** (vectors, matrices, solving systems at scale, eigenvalues): the language of data and of neural-network layers. Chapter 5’s systems of equations and Chapter 9’s dot product are the starting points.

- **Calculus** (limits, derivatives, integrals): the engine of gradient-based training. Chapter 10’s limits and series and Chapter 6’s functions lead directly into it.

- **Probability and statistics**: how to reason about uncertainty, estimate parameters, and test claims. Chapters 3 and 4 (percent, odds) and Chapter 11 (the A/B test) prepare the way.

- **Optimization**: gradient descent, constraints, and convexity, which extend Chapters 5, 9, and 10.

Suggested textbooks for each of these are listed under “Further reading” in the Bibliography.

# Glossary

This glossary gathers the key terms of Chapters 1–11. Each entry ends with the chapter (or chapters) where the term is developed; see the Index for every page where it is used.

\### A

\*\*A/B test\*\* \*(Ch. 11)\* — A controlled experiment that shows version A to one group and version B to another and compares a rate, such as the conversion rate, between them; the relative lift is $`\frac{p_B - p_A}{p_A}`$.

\*\*absolute value\*\* \*(Ch. 1, 9)\* — The distance of a number from zero, written $`|x|`$; equal to $`x`$ if $`x \ge 0`$ and $`-x`$ if $`x < 0`$.

\*\*accuracy\*\* \*(Ch. 3)\* — The fraction of predictions that are correct, $`\frac{TP + TN}{TP + TN + FP + FN}`$; misleading when classes are imbalanced.

\*\*activation function\*\* \*(Ch. 6)\* — A nonlinear function applied to a neuron’s weighted input, such as the sigmoid or ReLU; without it a stack of linear layers is just one linear map.

\*\*arithmetic sequence\*\* \*(Ch. 10)\* — A sequence in which consecutive terms differ by a constant, the common difference $`d`$: $`a_n = a_1 + (n-1)d`$.

\*\*asymptote\*\* \*(Ch. 6)\* — A line that a graph approaches without reaching as $`x`$ or $`y`$ grows without bound.

\*\*assumption\*\* \*(Ch. 11)\* — A simplification stated explicitly when building a model, such as “the price per unit is constant”; every model is only as good as its assumptions.

\### B

\*\*balance principle\*\* \*(Ch. 5)\* — The rule for solving equations: whatever operation is applied to one side must be applied to the other, so the solution set does not change.

\*\*base rate\*\* \*(Ch. 4)\* — How common an event is in the whole population; ignoring it makes rare-event results look more convincing than they are.

\*\*bias correction\*\* \*(Ch. 10)\* — A rescaling, such as dividing an exponential moving average by $`1 - \beta^t`$, that removes the pull toward the starting value of zero.

\*\*bigram\*\* \*(Ch. 11)\* — A pair of consecutive words; a bigram language model predicts each word from the one before it.

\*\*binomial coefficient\*\* \*(Ch. 7)\* — The number $`\binom{n}{k}`$ of ways to choose $`k`$ items from $`n`$; the coefficients in the expansion of $`(a + b)^n`$.

\*\*bounded sequence\*\* \*(Ch. 10)\* — A sequence whose terms all lie between two fixed numbers.

\*\*bounding box\*\* \*(Ch. 8)\* — The smallest axis-aligned rectangle containing an object, given by its corner coordinates.

\*\*break-even point\*\* \*(Ch. 11)\* — The quantity at which revenue equals total cost, so that profit is zero.

\### C

\*\*calibration\*\* \*(Ch. 3)\* — The agreement between a model’s stated probabilities and the observed frequencies; a score between $`0`$ and $`1`$ is not automatically a probability.

\*\*cardinality\*\* \*(Ch. 1)\* — The number of elements in a set, written $`|A|`$.

\*\*Cartesian plane\*\* \*(Ch. 8)\* — The plane in which each point is described by an ordered pair $`(x, y)`$ of distances from two perpendicular axes.

\*\*Cartesian product\*\* \*(Ch. 1)\* — The set $`A \times B`$ of all ordered pairs $`(a, b)`$ with $`a \in A`$ and $`b \in B`$.

\*\*Cauchy–Schwarz inequality\*\* \*(Ch. 9)\* — The bound $`|u \cdot v| \le \|u\|\,\|v\|`$ for the dot product of two vectors; it implies that cosine similarity lies in $`[-1, 1]`$.

\*\*clipping\*\* \*(Ch. 9)\* — Limiting a value to an interval $`[a, b]`$; used on rewards and on gradients to keep updates bounded.

\*\*coefficient\*\* \*(Ch. 5)\* — The constant factor multiplying a variable in a term; in $`3x^2`$ the coefficient is $`3`$.

\*\*common difference, common ratio\*\* \*(Ch. 10)\* — The constant amount added at each step of an arithmetic sequence, and the constant factor multiplying each step of a geometric sequence.

\*\*commutative, associative, distributive laws\*\* \*(Ch. 2)\* — The rules $`a + b = b + a`$, $`(a + b) + c = a + (b + c)`$, and $`a(b + c) = ab + ac`$ (and their analogues for multiplication) that justify rearranging arithmetic.

\*\*completing the square\*\* \*(Ch. 5, 7)\* — Rewriting $`x^2 + bx`$ as $`\left(x + \frac{b}{2}\right)^2 - \frac{b^2}{4}`$; the step that leads to the quadratic formula.

\*\*complex number\*\* \*(Ch. 1)\* — A number $`a + bi`$ with $`i^2 = -1`$; it can be pictured as the point $`(a, b)`$ in a plane.

\*\*composition\*\* \*(Ch. 6)\* — Applying one function after another: $`(f \circ g)(x) = f(g(x))`$.

\*\*compound interest\*\* \*(Ch. 10)\* — Interest that is earned on earlier interest, so the balance grows as a geometric sequence.

\*\*conclusion, hypothesis\*\* \*(Ch. 1)\* — In an implication $`p \to q`$, the hypothesis is $`p`$ and the conclusion is $`q`$.

\*\*confusion matrix\*\* \*(Ch. 3)\* — A table counting true positives, false positives, true negatives, and false negatives for a classifier.

\*\*constraint\*\* \*(Ch. 11)\* — A condition that a solution must satisfy, such as a budget or a capacity; optimization looks for the best solution that meets all constraints.

\*\*contrapositive\*\* \*(Ch. 1)\* — The statement $`\lnot q \to \lnot p`$, which is logically equivalent to $`p \to q`$ (unlike the converse $`q \to p`$).

\*\*convergence\*\* \*(Ch. 10)\* — A sequence converges to $`L`$ if its terms get and stay arbitrarily close to $`L`$; a series converges if its partial sums do.

\*\*coordinate system\*\* \*(Ch. 8)\* — A rule that assigns numbers to points of a space, such as Cartesian or polar coordinates.

\*\*cosine similarity\*\* \*(Ch. 9)\* — The number $`\frac{u \cdot v}{\|u\|\,\|v\|}`$, the cosine of the angle between two vectors; used to compare embeddings.

\*\*Cramer’s rule\*\* \*(Ch. 5)\* — A formula that solves a $`2 \times 2`$ linear system as a ratio of determinants.

\*\*cross-entropy\*\* \*(Ch. 6)\* — A loss that measures how well predicted probabilities match the true labels; it uses the logarithm of the predicted probability of the correct class.

\*\*curse of dimensionality\*\* \*(Ch. 8)\* — The effect that, in many dimensions, distances between random points become nearly equal and neighborhoods become empty, so distance-based methods lose power.

\### D

\*\*De Morgan’s laws\*\* \*(Ch. 1)\* — $`\lnot(p \land q) \equiv \lnot p \lor \lnot q`$ and $`\lnot(p \lor q) \equiv \lnot p \land \lnot q`$, and the matching laws for set complements.

\*\*decision boundary\*\* \*(Ch. 5, 8)\* — The set of inputs at which a classifier switches from one class to another; for a linear classifier it is a line or plane.

\*\*denominator\*\* \*(Ch. 3)\* — The bottom number of a fraction, which says into how many equal parts the whole is divided.

\*\*determinant\*\* \*(Ch. 5)\* — For a $`2 \times 2`$ system the number $`ad - bc`$; the system has a unique solution if and only if it is not zero.

\*\*dimensional analysis\*\* \*(Ch. 4)\* — Checking and converting quantities by treating units as symbols that cancel, using conversion factors equal to $`1`$.

\*\*direct proportion\*\* \*(Ch. 4)\* — A relation $`y = kx`$ in which doubling one quantity doubles the other.

\*\*discount factor\*\* \*(Ch. 10)\* — A number $`\gamma \in [0, 1)`$ that makes a reward $`t`$ steps in the future worth $`\gamma^t`$ times as much; it makes the infinite sum of rewards finite.

\*\*discriminant\*\* \*(Ch. 5)\* — The expression $`b^2 - 4ac`$, whose sign tells how many real roots $`ax^2 + bx + c = 0`$ has.

\*\*disparate impact ratio\*\* \*(Ch. 4)\* — The selection rate of one group divided by that of a reference group; ratios below $`0.8`$ violate the four-fifths rule of thumb.

\*\*divergence\*\* \*(Ch. 10)\* — The failure of a sequence or series to converge: the terms or partial sums grow without bound, oscillate, or approach no single value.

\*\*domain, codomain, range\*\* \*(Ch. 1, 6)\* — The set of allowed inputs of a function, the set in which its outputs lie, and the set of outputs actually produced.

\*\*dropout\*\* \*(Ch. 3)\* — A regularization method that switches off each unit at random with probability $`p`$ during training and rescales the others by $`\frac{1}{1 - p}`$.

\### E

\*\*effective horizon\*\* \*(Ch. 10)\* — About $`\frac{1}{1 - \gamma}`$ steps: how far ahead a discounted sum of rewards effectively looks.

\*\*element\*\* \*(Ch. 1)\* — An object that belongs to a set; $`x \in A`$ means $`x`$ is an element of $`A`$.

\*\*empty set\*\* \*(Ch. 1)\* — The set $`\emptyset`$ with no elements; it is a subset of every set.

\*\*equation\*\* \*(Ch. 5)\* — A statement that two expressions are equal; solving it means finding the values of the unknowns that make it true.

\*\*equivalent fractions, equivalent ratios\*\* \*(Ch. 3, 4)\* — Fractions or ratios that name the same number or relation, obtained by multiplying or dividing both parts by the same nonzero number.

\*\*Euclidean distance\*\* \*(Ch. 8)\* — The straight-line distance $`\sqrt{(x_2 - x_1)^2 + (y_2 - y_1)^2}`$ between two points.

\*\*exponent\*\* \*(Ch. 2)\* — The number that says how many times a base is multiplied by itself, as in $`a^n`$; extended to zero, negative, and fractional values by the laws of exponents.

\*\*exponential function\*\* \*(Ch. 6)\* — A function $`a b^x`$ with $`b > 0`$ in which the variable is in the exponent; it models growth and decay at a constant relative rate.

\*\*exponential moving average\*\* \*(Ch. 10)\* — A running average $`m_t = \beta m_{t-1} + (1 - \beta)x_t`$ in which older values are down-weighted geometrically; used for momentum and running statistics.

\*\*extraneous solution\*\* \*(Ch. 7)\* — A value that appears while solving an equation (for instance after squaring or clearing denominators) but does not satisfy the original equation.

\*\*extrapolation\*\* \*(Ch. 11)\* — Using a fitted model outside the range of the data it was fitted to; often unreliable.

\### F

\*\*F1 score\*\* \*(Ch. 3, 9)\* — The harmonic mean $`\frac{2PR}{P + R}`$ of precision and recall; it is low if either is low.

\*\*factorial\*\* \*(Ch. 2)\* — The product $`n! = n(n - 1)\cdots 2 \cdot 1`$, the number of orderings of $`n`$ distinct items; $`0! = 1`$.

\*\*factoring\*\* \*(Ch. 5, 7)\* — Writing an expression as a product of simpler expressions, such as $`x^2 - 9 = (x - 3)(x + 3)`$.

\*\*feasible region\*\* \*(Ch. 7, 9)\* — The set of points satisfying all constraints of an optimization problem.

\*\*feature space\*\* \*(Ch. 8)\* — The coordinate space in which each example is a point whose coordinates are its feature values.

\*\*Fibonacci sequence\*\* \*(Ch. 10)\* — The sequence $`1, 1, 2, 3, 5, 8, \ldots`$ defined recursively by $`a_n = a_{n-1} + a_{n-2}`$.

\*\*floating point\*\* \*(Ch. 1, 3)\* — The way computers store real numbers as a sign, a significand, and an exponent; most real numbers can only be approximated, so equality tests should use a tolerance.

\*\*fraction\*\* \*(Ch. 3)\* — A number $`\frac{a}{b}`$ with $`b \ne 0`$ that represents $`a`$ parts of size $`\frac{1}{b}`$.

\*\*function\*\* \*(Ch. 1, 6)\* — A rule that assigns to each input in its domain exactly one output.

\### G

\*\*geometric mean\*\* \*(Ch. 9)\* — The number $`\sqrt{ab}`$ (in general the $`n`$th root of a product); suited to growth factors and ratios.

\*\*geometric sequence, geometric series\*\* \*(Ch. 10)\* — A sequence whose consecutive terms have a constant ratio $`r`$, and the sum of its terms; the infinite series converges to $`\frac{a}{1 - r}`$ if $`|r| < 1`$.

\*\*gradient descent\*\* \*(Ch. 5, 10)\* — An iterative method that minimizes a function by repeatedly stepping against its slope: $`x \leftarrow x - \eta f'(x)`$.

\*\*greatest common divisor\*\* \*(Ch. 3)\* — The largest integer that divides two integers exactly; found by Euclid’s algorithm and used to reduce fractions.

\### H

\*\*harmonic mean\*\* \*(Ch. 9, 11)\* — The number $`\frac{2ab}{a + b}`$ (the reciprocal of the average of the reciprocals); correct for averaging rates over equal distances.

\*\*harmonic series\*\* \*(Ch. 10)\* — The series $`1 + \frac{1}{2} + \frac{1}{3} + \cdots`$, which diverges even though its terms tend to zero.

\*\*Huber loss\*\* \*(Ch. 9)\* — A loss that is quadratic for small errors and linear for large ones, so it is smooth near zero but not dominated by outliers.

\*\*hyperparameter\*\* \*(Ch. 4)\* — A setting chosen before training, such as the learning rate or batch size, rather than learned from the data.

\### I

\*\*identity\*\* \*(Ch. 5)\* — An equation true for every value of its variables, such as $`(a + b)^2 = a^2 + 2ab + b^2`$.

\*\*implication\*\* \*(Ch. 1)\* — The statement $`p \to q`$, false only when $`p`$ is true and $`q`$ is false.

\*\*inequality\*\* \*(Ch. 7, 9)\* — A statement that one quantity is less than or greater than another; multiplying by a negative number reverses it.

\*\*infinite series\*\* \*(Ch. 10)\* — The sum of infinitely many terms, defined as the limit of its partial sums when that limit exists.

\*\*intersection over union\*\* \*(Ch. 8)\* — The area of the overlap of two regions divided by the area of their union; a score between $`0`$ and $`1`$ for comparing bounding boxes.

\*\*interval notation\*\* \*(Ch. 1, 7)\* — A compact way to write sets of numbers: $`[a, b]`$ includes its endpoints and $`(a, b)`$ excludes them.

\*\*inverse function\*\* \*(Ch. 6)\* — A function $`f^{-1}`$ that undoes $`f`$: $`f^{-1}(f(x)) = x`$; it exists when $`f`$ is one-to-one.

\*\*inverse proportion\*\* \*(Ch. 4)\* — A relation $`y = \frac{k}{x}`$ in which the product $`xy`$ is constant.

\*\*irrational number\*\* \*(Ch. 1)\* — A real number that is not a ratio of integers; its decimal expansion neither terminates nor repeats.

\### K

\*\*$`k`$-nearest neighbors\*\* \*(Ch. 8)\* — A method that predicts the label of a point from the labels of the $`k`$ closest training points under a chosen distance.

\### L

\*\*L1 loss, L2 loss\*\* \*(Ch. 9)\* — The absolute error $`|e|`$ and the squared error $`e^2`$; the L2 loss penalizes large errors much more strongly.

\*\*Laplace smoothing\*\* \*(Ch. 3)\* — Adding one imaginary occurrence of every outcome to the counts so that no estimated probability is exactly zero.

\*\*lasso\*\* \*(Ch. 9)\* — A regularization method that adds the sum of absolute values of the parameters to the loss; it drives some parameters exactly to zero.

\*\*learning rate\*\* \*(Ch. 5, 10)\* — The step size $`\eta`$ of gradient descent.

\*\*learning-rate schedule\*\* \*(Ch. 10)\* — A rule that changes the learning rate during training, such as warm-up followed by exponential or step decay.

\*\*least common multiple\*\* \*(Ch. 3)\* — The smallest positive integer that is a multiple of two integers; the natural common denominator of two fractions.

\*\*least squares\*\* \*(Ch. 7, 11)\* — Fitting a model by minimizing the sum of squared residuals.

\*\*limit\*\* \*(Ch. 10)\* — The value $`L`$ that the terms of a sequence approach: for every $`\varepsilon > 0`$ eventually $`|a_n - L| < \varepsilon`$.

\*\*linear function\*\* \*(Ch. 6)\* — A function $`f(x) = mx + b`$ whose graph is a straight line with slope $`m`$ and intercept $`b`$.

\*\*linear interpolation\*\* \*(Ch. 8)\* — Finding a point between $`P`$ and $`Q`$ as $`(1 - t)P + tQ`$ with $`0 \le t \le 1`$.

\*\*linear programming\*\* \*(Ch. 5, 9)\* — Optimizing a linear function over a region defined by linear inequalities; the optimum lies at a corner point.

\*\*logarithm\*\* \*(Ch. 2)\* — The exponent to which a base must be raised to give a number: $`\log_b x = y`$ means $`b^y = x`$.

\*\*logit, log-odds\*\* \*(Ch. 4, 6)\* — The function $`\ln\frac{p}{1 - p}`$ that maps a probability to the whole real line; the inverse of the sigmoid.

\*\*logically equivalent\*\* \*(Ch. 1)\* — Two statements that have the same truth value in every case, written $`\equiv`$.

\*\*loss function\*\* \*(Ch. 2, 6)\* — A function that measures how far a model’s predictions are from the targets; training minimizes it.

\*\*lowest terms\*\* \*(Ch. 3)\* — A fraction whose numerator and denominator have no common factor larger than $`1`$.

\### M

\*\*machine epsilon\*\* \*(Ch. 1)\* — The gap between $`1`$ and the next larger floating-point number; about $`2.2 \times 10^{-16}`$ for `float64`.

\*\*macro average, micro average\*\* \*(Ch. 3)\* — Two ways of averaging a metric over classes: the macro average takes the plain mean of the per-class values, the micro average pools all counts first.

\*\*Manhattan, Chebyshev, and Minkowski distance\*\* \*(Ch. 8)\* — The distances $`|\Delta x| + |\Delta y|`$, $`\max(|\Delta x|, |\Delta y|)`$, and $`\left(\sum |\Delta_i|^p\right)^{1/p}`$; the Minkowski family contains the other two and the Euclidean distance as special cases.

\*\*margin\*\* \*(Ch. 8, 9, 11)\* — The distance between a decision boundary and the nearest example (Ch. 8, 9), or the difference between price and cost per unit (Ch. 11).

\*\*mathematical model\*\* \*(Ch. 11)\* — A simplified description of a real situation by equations or functions, with variables for what changes and parameters for what is fixed.

\*\*mean, median\*\* \*(Ch. 9)\* — The average of the values and their middle value; the mean minimizes squared error and the median minimizes absolute error.

\*\*midpoint\*\* \*(Ch. 8)\* — The point halfway between two points, with coordinates equal to the averages of theirs.

\*\*min–max scaling\*\* \*(Ch. 3)\* — Rescaling data to $`[0, 1]`$ by $`x' = \frac{x - x_{\min}}{x_{\max} - x_{\min}}`$.

\*\*mixup\*\* \*(Ch. 8)\* — A training method that creates new examples as linear interpolations of pairs of examples and of their labels.

\*\*modeling cycle\*\* \*(Ch. 11)\* — The loop of formulating a model, solving it, interpreting the answer, and validating it against reality, then refining the model.

\*\*modulo\*\* \*(Ch. 2)\* — The operation giving the remainder after division; written `a % b` in Python.

\*\*monotone sequence\*\* \*(Ch. 10)\* — A sequence that never decreases (or never increases).

\### N

\*\*natural logarithm\*\* \*(Ch. 2)\* — The logarithm $`\ln x`$ to the base $`e \approx 2.71828`$.

\*\*normal equations\*\* \*(Ch. 11)\* — The equations $`(X^{\top}X)\beta = X^{\top}y`$ whose solution minimizes the sum of squared residuals in linear regression.

\*\*numerator\*\* \*(Ch. 3)\* — The top number of a fraction, which says how many parts are taken.

\*\*numerical stability\*\* \*(Ch. 2, 5, 7)\* — The property of a computation that its result is not ruined by rounding errors; softmax and log-sum-exp are made stable by subtracting the maximum.

\### O

\*\*odds\*\* \*(Ch. 4)\* — The ratio $`\frac{p}{1 - p}`$ of the probability of an event to the probability that it does not happen.

\*\*one-to-one function\*\* \*(Ch. 6)\* — A function that gives different outputs for different inputs; it passes the horizontal line test and has an inverse.

\*\*order of operations\*\* \*(Ch. 2)\* — The agreed order for evaluating an expression: parentheses, exponents, multiplication and division, then addition and subtraction, each level from left to right.

\*\*ordered pair\*\* \*(Ch. 8)\* — Two numbers $`(x, y)`$ in which the order matters.

\*\*overfitting\*\* \*(Ch. 11)\* — Fitting a model so closely to the training data that it captures noise and predicts new data poorly.

\### P

\*\*parabola\*\* \*(Ch. 5, 6)\* — The graph of a quadratic function; it has a vertex and a line of symmetry.

\*\*parameter\*\* \*(Ch. 11)\* — A number in a model that is fixed for a given situation or learned from data, such as the slope and intercept of a line.

\*\*partial sum\*\* \*(Ch. 10)\* — The sum $`S_n = a_1 + \cdots + a_n`$ of the first $`n`$ terms of a series.

\*\*Pascal’s triangle\*\* \*(Ch. 7)\* — The triangular array of binomial coefficients in which each entry is the sum of the two above it.

\*\*percent, percentage point\*\* \*(Ch. 3)\* — One part in a hundred; a percentage point is the difference between two percentages, whereas a percent change is relative.

\*\*piecewise function\*\* \*(Ch. 6, 11)\* — A function defined by different formulas on different parts of its domain.

\*\*polar coordinates\*\* \*(Ch. 8)\* — Describing a point by its distance $`r`$ from the origin and its angle $`\theta`$.

\*\*polynomial\*\* \*(Ch. 5)\* — A sum of terms of the form $`a x^n`$ with whole-number exponents.

\*\*polynomial features\*\* \*(Ch. 5)\* — Extra inputs such as $`x^2`$ and $`xy`$ that let a linear model fit curved relationships.

\*\*positional encoding\*\* \*(Ch. 6, 10)\* — Numbers added to a transformer’s inputs to tell it the position of each token; the sinusoidal version uses sines and cosines with geometrically spaced frequencies.

\*\*power set\*\* \*(Ch. 1)\* — The set $`\mathcal{P}(A)`$ of all subsets of $`A`$; it has $`2^{|A|}`$ elements.

\*\*precision\*\* \*(Ch. 3)\* — The fraction of predicted positives that are truly positive, $`\frac{TP}{TP + FP}`$.

\*\*predicate, quantifier\*\* \*(Ch. 1)\* — A statement with a variable that becomes true or false when the variable is given a value, and the words “for all” ($`\forall`$) and “there exists” ($`\exists`$) that bind it.

\*\*proposition\*\* \*(Ch. 1)\* — A statement that is either true or false.

\*\*$`p`$-series\*\* \*(Ch. 10)\* — The series $`\sum \frac{1}{n^p}`$, which converges if and only if $`p > 1`$.

\### Q

\*\*quadratic equation\*\* \*(Ch. 5)\* — An equation $`ax^2 + bx + c = 0`$ with $`a \ne 0`$.

\*\*quadratic formula\*\* \*(Ch. 5)\* — The solution $`x = \frac{-b \pm \sqrt{b^2 - 4ac}}{2a}`$ of a quadratic equation.

\*\*quantization\*\* \*(Ch. 3)\* — Storing numbers with fewer bits, which rounds them to a coarser grid.

\### R

\*\*ratio\*\* \*(Ch. 4)\* — A comparison of two quantities by division, written $`a : b`$ or $`\frac{a}{b}`$.

\*\*ratio test\*\* \*(Ch. 10)\* — A convergence test for series: if $`\lim |a_{n+1}/a_n| < 1`$ the series converges, if $`> 1`$ it diverges, and if $`= 1`$ the test is inconclusive.

\*\*rational number\*\* \*(Ch. 1)\* — A number that can be written as $`\frac{a}{b}`$ with integers $`a`$ and $`b \ne 0`$.

\*\*recall\*\* \*(Ch. 3)\* — The fraction of true positives that are found, $`\frac{TP}{TP + FN}`$.

\*\*recursive definition\*\* \*(Ch. 10)\* — A definition of each term of a sequence from earlier terms, together with starting values.

\*\*regression\*\* \*(Ch. 11)\* — Fitting a function to data in order to predict a numerical target.

\*\*regularization\*\* \*(Ch. 9)\* — Adding a penalty on the size of the parameters (such as lasso or ridge) to keep a model simple.

\*\*ReLU\*\* \*(Ch. 6)\* — The rectified linear unit $`\max(0, x)`$, a widely used activation function; the leaky version keeps a small slope for $`x < 0`$.

\*\*residual\*\* \*(Ch. 11)\* — The difference between an observed value and the value predicted by a model.

\*\*ridge\*\* \*(Ch. 9)\* — A regularization method that adds the sum of squares of the parameters to the loss; it shrinks parameters but rarely makes them exactly zero.

\*\*Robbins–Monro conditions\*\* \*(Ch. 10)\* — The step-size conditions $`\sum \eta_t = \infty`$ and $`\sum \eta_t^2 < \infty`$ under which stochastic approximation converges.

\*\*root\*\* \*(Ch. 2, 5)\* — A number whose power is a given value, such as $`\sqrt{x}`$; also a solution of $`f(x) = 0`$.

\*\*rounding\*\* \*(Ch. 3)\* — Replacing a number by a nearby number with fewer digits; “round half to even” sends ties to the even neighbor.

\### S

\*\*$`R^2`$ (coefficient of determination)\*\* \*(Ch. 11)\* — The share of the variation of $`y`$ explained by a model: $`1`$ for a perfect fit and $`0`$ for a model no better than the mean.

\*\*scientific notation\*\* \*(Ch. 2)\* — Writing a number as $`m \times 10^k`$ with $`1 \le |m| < 10`$.

\*\*sensitivity analysis\*\* \*(Ch. 11)\* — Studying how the answer of a model changes when its assumptions or parameters change a little.

\*\*sequence\*\* \*(Ch. 10)\* — An ordered list of numbers $`a_1, a_2, a_3, \ldots`$; a function whose inputs are the positive integers.

\*\*series\*\* \*(Ch. 10)\* — The sum of the terms of a sequence.

\*\*set\*\* \*(Ch. 1)\* — A collection of distinct objects in which order and repetition do not matter.

\*\*shoelace formula\*\* \*(Ch. 8)\* — A formula for the area of a polygon from the coordinates of its vertices listed in order.

\*\*sigma notation\*\* \*(Ch. 10)\* — The symbol $`\sum`$ for a sum, with the index and its limits written below and above.

\*\*sigmoid\*\* \*(Ch. 1, 6)\* — The function $`\sigma(x) = \frac{1}{1 + e^{-x}}`$ that maps the real line to $`(0, 1)`$.

\*\*significant figures\*\* \*(Ch. 3)\* — The digits of a number that carry information, counted from the first nonzero digit.

\*\*slope\*\* \*(Ch. 6, 8)\* — The change in $`y`$ per unit change in $`x`$ along a line: $`m = \frac{y_2 - y_1}{x_2 - x_1}`$.

\*\*soft thresholding\*\* \*(Ch. 9)\* — The operation $`\operatorname{sign}(x)\max(|x| - \lambda, 0)`$ that shrinks a value toward zero by $`\lambda`$ and sets small values to zero; it is the solution step behind the lasso.

\*\*softmax\*\* \*(Ch. 2)\* — The function that turns a vector $`z`$ into probabilities $`\frac{e^{z_i}}{\sum_j e^{z_j}}`$.

\*\*stratified split\*\* \*(Ch. 3, 4)\* — Dividing data into training and test sets so that each keeps the class proportions of the whole.

\*\*subset\*\* \*(Ch. 1)\* — A set $`A`$ is a subset of $`B`$ if every element of $`A`$ is an element of $`B`$.

\*\*system of equations\*\* \*(Ch. 5, 11)\* — Several equations that must hold at the same time; its solution satisfies all of them.

\### T

\*\*telescoping series\*\* \*(Ch. 10)\* — A series whose terms cancel in pairs so that the partial sum collapses to a few terms.

\*\*temperature\*\* \*(Ch. 6)\* — A positive number $`T`$ that divides the inputs of softmax; small $`T`$ makes the output more peaked and large $`T`$ makes it flatter.

\*\*tolerance\*\* \*(Ch. 3, 9, 10)\* — A small allowed error; absolute tolerance is a fixed amount and relative tolerance scales with the size of the numbers (compare with `isclose`).

\*\*traveling salesman problem\*\* \*(Ch. 11)\* — Finding the shortest round trip through a set of cities; the number of routes grows factorially, so exact search is impractical for many cities.

\*\*triangle inequality\*\* \*(Ch. 8, 9)\* — The rule $`|a + b| \le |a| + |b|`$; for distances, the direct route is never longer than a detour.

\*\*truth table\*\* \*(Ch. 1)\* — A table listing the truth value of a compound statement for every combination of truth values of its parts.

\### U

\*\*underflow, overflow\*\* \*(Ch. 1, 2)\* — A floating-point result that is too close to zero to represent (it becomes $`0`$) or too large to represent (it becomes infinity).

\*\*union, intersection, complement\*\* \*(Ch. 1)\* — The sets of elements in at least one, in both, or in none of the given sets (the complement is relative to a universal set).

\### V

\*\*variable\*\* \*(Ch. 5, 11)\* — A symbol that stands for a number that can change or is unknown.

\*\*vertex\*\* \*(Ch. 5, 6, 11)\* — The turning point of a parabola, at $`x = -\frac{b}{2a}`$.

\### W

\*\*Welford’s algorithm\*\* \*(Ch. 7)\* — A one-pass method for computing the mean and variance that avoids the cancellation error of the formula “mean of squares minus square of the mean”.

\*\*word problem\*\* \*(Ch. 11)\* — A problem stated in words that must be translated into mathematics before it can be solved.

\### Z

\*\*zero-product rule\*\* \*(Ch. 5)\* — If $`uv = 0`$ then $`u = 0`$ or $`v = 0`$; the basis for solving equations by factoring.

# Bibliography

This list combines the references of Chapters 1–11, with duplicates merged and the entries sorted alphabetically. It is followed by suggestions for further reading.

- Aggarwal, C. C., Hinneburg, A., and Keim, D. A. (2001). On the surprising behavior of distance metrics in high dimensional space. *International Conference on Database Theory (ICDT)*, 420–434.

- Anton, H., Bivens, I., and Davis, S. (2013). *Calculus: Early Transcendentals*. Wiley.

- Applegate, D. L., Bixby, R. E., Chvátal, V., and Cook, W. J. (2006). *The Traveling Salesman Problem: A Computational Study*. Princeton University Press.

- Barocas, S., Hardt, M., and Narayanan, A. (2023). *Fairness and Machine Learning: Limitations and Opportunities*. MIT Press.

- Beyer, K., Goldstein, J., Ramakrishnan, R., and Shaft, U. (1999). When is “nearest neighbor” meaningful? *International Conference on Database Theory (ICDT)*, 217–235.

- Blitzer, R. (2017). *Algebra and Trigonometry*. Pearson.

- Box, G. E. P., Jenkins, G. M., Reinsel, G. C., and Ljung, G. M. (2015). *Time Series Analysis: Forecasting and Control*, 5th ed. Wiley.

- Chawla, N. V., Bowyer, K. W., Hall, L. O., and Kegelmeyer, W. P. (2002). SMOTE: Synthetic minority over-sampling technique. *Journal of Artificial Intelligence Research*, 16, 321–357.

- Cobbe, K., et al. (2021). Training verifiers to solve math word problems. *arXiv:2110.14168*.

- COMAP. (2019). *For All Practical Purposes: Mathematical Literacy in Today’s World*. W. H. Freeman.

- Cortes, C., and Vapnik, V. (1995). Support-vector networks. *Machine Learning*, 20, 273–297.

- Everingham, M., et al. (2010). The PASCAL Visual Object Classes (VOC) challenge. *International Journal of Computer Vision*, 88(2), 303–338.

- Giordano, F. R., Weir, M. D., and Fox, W. P. (2013). *A First Course in Mathematical Modeling*. Brooks Cole.

- Goldberg, D. (1991). What every computer scientist should know about floating-point arithmetic. *ACM Computing Surveys*, 23(1), 5–48.

- Goodfellow, I., Bengio, Y., and Courville, A. (2016). *Deep Learning*. MIT Press.

- Goyal, P., et al. (2017). Accurate, large minibatch SGD: Training ImageNet in 1 hour. *arXiv:1706.02677*.

- Graham, R. L., Knuth, D. E., and Patashnik, O. (1994). *Concrete Mathematics*. Addison-Wesley.

- Harris, C. R., et al. (2020). Array programming with NumPy. *Nature*, 585, 357–362.

- Hastie, T., Tibshirani, R., and Friedman, J. (2009). *The Elements of Statistical Learning*, 2nd ed. Springer.

- He, H., and Garcia, E. A. (2009). Learning from imbalanced data. *IEEE Transactions on Knowledge and Data Engineering*, 21(9), 1263–1284.

- Hochreiter, S., and Schmidhuber, J. (1997). Long short-term memory. *Neural Computation*, 9(8), 1735–1780.

- Hoffmann, J., et al. (2022). Training compute-optimal large language models. *arXiv:2203.15556*.

- Huber, P. J. (1964). Robust estimation of a location parameter. *The Annals of Mathematical Statistics*, 35(1), 73–101.

- Hunter, J. D. (2007). Matplotlib: A 2D graphics environment. *Computing in Science & Engineering*, 9(3), 90–95.

- Jurafsky, D., and Martin, J. H. (2024). *Speech and Language Processing*, 3rd ed. draft. Stanford University.

- Kaplan, J., et al. (2020). Scaling laws for neural language models. *arXiv:2001.08361*.

- Kingma, D. P., and Ba, J. (2015). Adam: A method for stochastic optimization. *International Conference on Learning Representations (ICLR)*.

- Lay, D. C. (2012). *Linear Algebra and Its Applications*. Pearson.

- Larson, R., and Hostetler, R. P. (2013). *Precalculus with Limits*. Cengage Learning.

- Manning, C. D., Raghavan, P., and Schütze, H. (2008). *Introduction to Information Retrieval*. Cambridge University Press.

- Meurer, A., et al. (2017). SymPy: Symbolic computing in Python. *PeerJ Computer Science*, 3, e103.

- Minsky, M., and Papert, S. (1969). *Perceptrons*. MIT Press.

- Pólya, G. (1945). *How to Solve It*. Princeton University Press.

- Python Software Foundation. *The Python Language Reference: Expressions (operator precedence)*. <https://docs.python.org/3/reference/expressions.html>

- Python Software Foundation. *The Python Standard Library: fractions, decimal, math*. <https://docs.python.org/3/library/>

- Robbins, H., and Monro, S. (1951). A stochastic approximation method. *The Annals of Mathematical Statistics*, 22(3), 400–407.

- Rosen, K. H. (2018). *Discrete Mathematics and Its Applications*. McGraw-Hill Education.

- Siadati, S. (2010). *Fundamentals of Mathematics for Data Science*. <https://doi.org/10.13140/RG.2.2.31142.75841/3>

- Siadati, S. (2021). *Mathematical and statistical foundations of AI*. <https://doi.org/10.5281/zenodo.15713364>

- Siadati, S. (2026). *BizX* (version 0.1.8) \[Python package\]. <https://pypi.org/project/bizx/>

- Smith, R. T. (2017). *Mathematics: Its Power and Utility*. Cengage Learning.

- Stewart, J. (2015). *Calculus: Early Transcendentals*. Cengage Learning.

- Stewart, J. (2015). *Precalculus: Mathematics for Calculus*. Cengage Learning.

- Sutton, R. S., and Barto, A. G. (2018). *Reinforcement Learning: An Introduction*, 2nd ed. MIT Press.

- Tibshirani, R. (1996). Regression shrinkage and selection via the lasso. *Journal of the Royal Statistical Society, Series B*, 58(1), 267–288.

- Vaswani, A., et al. (2017). Attention is all you need. *Advances in Neural Information Processing Systems*, 30.

- Welford, B. P. (1962). Note on a method for calculating corrected sums of squares and products. *Technometrics*, 4(3), 419–420.

- Zhang, H., Cisse, M., Dauphin, Y. N., and Lopez-Paz, D. (2018). mixup: Beyond empirical risk minimization. *International Conference on Learning Representations (ICLR)*.
