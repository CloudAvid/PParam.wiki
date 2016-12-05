Welcome to the XList wiki!
# Read-Copy Update(RCU)
## 1 what is RCU?
RCU achieves scalability improvements by allowing reads to occur concurrently with up-
dates. RCU supports concurrency between a single updater and multiple readers. RCU is
made up of three fundamental mechanisms:
1. Publish-Subscribe Mechanism (for insertion)
2. Wait For Pre-Existing RCU Readers to Complete (for deletion)
3. Maintain Multiple Versions of Recently Updated Objects (for readers)
