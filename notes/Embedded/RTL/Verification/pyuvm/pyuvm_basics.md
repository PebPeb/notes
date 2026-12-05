# [PYUVM](https://pyuvm.readthedocs.io/en/latest/docsources/README.html#) Basics


Why separate sequence from driver at all?

This is the core UVM idea — separation of stimulus generation from stimulus execution:

- Sequence = "what to test" (data/scenario level, reusable across different bus protocols or drivers)
- Driver = "how to drive it" (pin-wiggling, protocol timing, DUT-specific)

``` python
import pyuvm
from pyuvm import *
```

## Sequence

``` python
class MySeqItem(uvm_sequence_item):
  def __init__(self, name, a, b, op):
    super().__init__(name)
    self.a = a
    self.b = b
    self.op = op

class MySequence(uvm_sequence):
  async def body(self):
    for _ in range(10):
      item = MySeqItem("item", random.randint(0,255), random.randint(0,255), random.choice(ops))
      await self.start_item(item)
      await self.finish_item(item)
```

**The handshake with the driver**
- start_item(item) — waits until the sequencer/driver is ready to accept a new item
- finish_item(item) — hands the item off and waits until the driver signals it's done (item_done())

