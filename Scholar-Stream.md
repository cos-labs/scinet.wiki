# Scholar Processing Stream

1. Imports
```python
import json
from pymongo import MongoClient
```

1. Load fixture data
```python
submission = json.load(open('app/tests/citelet_valid_sample_highwire.json'))
```

1. Import JSONController
```python
from app.json_controller import JSONController
```

1. Initialize controller
```python
controller = JSONController(submission, MongoClient())
```

1. Validate submission
```python
controller.validate()
```

1. Parse submission
```python
results = controller.parse()
```