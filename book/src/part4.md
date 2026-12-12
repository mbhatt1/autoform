# Part IV: Proving It Works

Testing a traditional program asks whether its outputs match its specification. Testing a machine-learning system asks a harder set of questions. Is the data still what the model was trained on? Is the model good enough for the purpose it now serves, rather than the purpose it was measured against? Is the pipeline that produces the model doing what its authors intended, even when it fails without raising an error? And does the whole system behave acceptably once real users and real operators are involved?

Part IV organizes quality assurance around these questions. It begins with the foundations that carry over from software engineering, such as testing, code review, and static analysis, and then extends them to models, data, pipelines, and production. The last chapter in this part explains why some of the most important evidence about a system can only be gathered by observing it in use, and how to do so responsibly.
