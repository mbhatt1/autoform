# Preface

Most machine-learning projects do not fail because the model is bad. They fail because the people building them treated the model as the product. A team trains a classifier that scores well on a spreadsheet, then discovers that the data arrives late, the labels mean something different in production, nobody agreed on what a wrong answer costs, and the one engineer who understands the feature pipeline is on leave. The model works. The system does not.

This book is about the system. It is written for software engineers who have been asked to ship a feature that depends on a learned component, for data scientists who want their work to survive contact with users, and for technical leads and product managers who need to make decisions about machine learning without becoming specialists in it. It assumes you can read code and have a rough sense of what a model does. It does not assume you have built a production system before.

The book is organized around the path a project actually travels. It starts with the foundations: what a machine-learning component is, how it fits into a larger system, and what vocabulary the two cultures of data science and software engineering use, often for the same thing. It then moves to the questions that should come before any code is written. Should this problem use learning at all? What does success look like, and how would you measure it? What happens when the model is wrong, and who notices?

Next comes the engineering. The book covers architecture, serving, automation, scaling, and operations, with attention to the places where machine-learning systems differ from ordinary services. After that, it turns to quality assurance, which for these systems extends well beyond unit tests: to data, to models, to pipelines, and to the system as a whole, including its behavior in production. The middle of the book addresses how teams are organized and how processes and technical debt shape what they can deliver. The final part deals with responsibility: legal obligations, reproducibility, explanations, fairness, safety, security, and accountability. These topics are not an optional coda. They are engineering requirements, and they are easier to meet when they are designed in from the start.

Each chapter opens with a concrete scenario and returns to it when it helps. Scenarios are invented, and the numbers in them are illustrative. Each chapter closes with a summary and a short list of further readings. Appendix A collects checklists you can adapt for your own reviews, and Appendix B is a glossary of the terms that come up most often.

You do not need to read the book front to back. If you are scoping a project, begin with Part II. If you are on call for a system that is already running, start with Chapters 14, 17, and 19. If you are writing a policy or preparing for an audit, Part VI is written to be read on its own.

Good machine-learning systems are built by people who respect both the statistics and the software. I hope this book helps you hold both in mind.

# Acknowledgments

Thanks to the engineers, data scientists, reviewers, and operators whose questions and corrections shaped these pages. Their experience with failed launches and quiet successes is the raw material for most of the practical advice here. Any remaining errors are the author's responsibility.

# About the Author

The author works on building and operating software systems that include learned components. This book reflects years of experience with projects that ranged from small internal tools to services used by many people every day.
