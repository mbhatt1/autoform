# Preface

Machine-learning projects rarely fail because the model is bad. More often they fail because the people building them treated the model as the product. A team trains a classifier that scores well on a spreadsheet, then discovers that the data arrives late, the labels mean something different in production, nobody agreed on what a wrong answer costs, and the one engineer who understands the feature pipeline is on leave. The model works. The system does not.

This book is about the system. It is written for software engineers who have been asked to ship a feature that depends on a learned component, for data scientists who want their work to survive contact with users, for technical leads and product managers who need to make decisions about machine learning without becoming specialists in it, and for students preparing for any of those roles. It assumes you can read code and have a rough sense of what a model does. It does not assume you have built a production system before.

The book has six parts. Part I lays the foundations: why machine learning is a software problem, how data scientists and software engineers differ in their habits, how a model fits into a larger system, and what vocabulary the two crafts use, sometimes with different meanings for the same word. Part II covers the questions that should come before any code is written: whether the problem should use learning at all, what success looks like and how to measure it, what the system is required to do, and what happens when the model is wrong.

Part III is the engineering. It covers architecture, the quality attributes of learned components, serving, pipeline automation, scaling, operations, and the harness engineering that surrounds agents and other systems built on large pretrained models, with attention to the places where machine-learning systems differ from ordinary services. Part IV turns to quality assurance, which for these systems extends well beyond unit tests: to models, to data, to pipelines, and to the system as a whole, including its behavior in production. Part V addresses how the work is organized: process models, interdisciplinary teams, and technical debt. Part VI deals with responsibility: legal and ethical obligations, versioning and reproducibility, explanations, fairness, safety, security, privacy, transparency, and accountability. These topics come last in the book but not in a project. They are engineering requirements, and they are easier to meet when they are designed in from the start.

Most chapters are built around a concrete scenario, and Part I follows a single one, a small start-up that turns photographed receipts and supplier invoices into bookkeeping entries. The scenarios are invented, and the numbers in them are illustrative. Each chapter closes with a summary and a short list of further readings. Appendix A collects checklists you can adapt for your own reviews, Appendix B is a glossary of the terms that come up most often, and Appendix C gathers six reference architectures, each reduced to one diagram, the numbers you have to decide, and the ways it usually breaks.

This is a book for people who build software. The chapters carry architecture diagrams, schemas, configuration, and code listings alongside the argument, and the listings are meant to be read as closely as the prose. They are short enough to follow on the page and are written to be adapted to your system, not pasted into it.

You do not need to read the book front to back. Chapter 4 defines the vocabulary the rest of the book relies on, so it is worth reading whatever your route. If you are scoping a project, begin with Part II. If you are on call for a system that is already running, start with Chapter 14 on operations, Chapter 18 on data quality, and Chapter 20 on testing in production. If you are writing a policy or preparing for an audit, Part VI can be read on its own.

Good machine-learning systems are built by people who respect both the statistics and the software. I hope this book helps you hold both in mind.

# Acknowledgments

Thanks to the engineers, data scientists, reviewers, and operators whose questions and corrections shaped these pages. Their experience with failed launches and quiet successes is the raw material for most of the practical advice here. Any remaining errors are the author's responsibility.

# About the Author

The author works on building and operating software systems that include learned components. This book draws on projects that ranged from small internal tools to services used by many people every day.
