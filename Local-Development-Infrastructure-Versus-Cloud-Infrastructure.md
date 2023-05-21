It's easy to use the debugger on a node JS express Web server which is running locally on the development machine. It's more difficult to debug issues in code in the AWS lambda code execution environment in the cloud. Therefore I propose that there are two different infrastructure approaches for local versus cloud deployment.

Because the infrastructure approaches will be different, we will want them to share as much code as possible, so the debugging efforts in the local environment will solve and encounter the same issues that would happen in the cloud deployment AWS lambda environment.

Therefore it makes sense that there would be an environment agnostic code base with an interface that would be accessed through either a Web server program or AWS lambda functions.

![image](https://github.com/austinrafter/interactive-resume/assets/5856981/883b42ef-77e1-423c-af64-f3b450dd9614)

Here is some incompletes zero code I wrote it while I was coming up with this multi infrastructure approach. Purpose of this pseudocode is to further demonstrate how a shared library can be used across two different infrastructure approaches, a locally running express JS web server, and a remotely deployed cloud-based AWS lambda environment:

```typescript
const 

interface AIWebServer {
    // Will be invoked locally and in the cloud. "Tell me about XYZ."
    queryAI(query: string): Promise<string>

    // Will only be invoked locally. Updates the vector database with document embeddings.
    updateKnowledgeBase(): Promise<void>
}

interface AIWebServerConfig {
    llmkKey: string             // Key for an LLM like Cohere AI
    storageKey: string          // Key for a storage solution like Upstash
    vectorBaseKey: string       // Key for a vector database like Pinecone
}
class AIWebServerImplementation implements AIWebServer {
    constructor(config: AIWebServerConfig) {
        this.llmkKey = config.llmkKey
        this.storageKey = config.storageKey
        this.vectorBaseKey = config.vectorBaseKey
    }
    async queryAI(query: string): Promise<string> {
        // Call the AI libraries, sdks, services
    }

    async updateKnowledgeBase(): Promise<void> {
        // Call the AI libraries, sdks, services
    }
}

// over in express server app......
const app = express()

// See https://expressjs.com/en/4x/api.html
app.get("/query", async (req, res) => {
    const aiWebServer = new AIWebServerImplementation(aiWebServerConfig)
    const query = req.query.query // "Tell me about Austin's projects involving Python"
    const result = await aiWebServer.queryAI(query)
    res.send(result)
})

// over in the aws lambda bundle....
var ApiBuilder = require('claudia-api-builder'),
    api = new ApiBuilder();

module.exports = api;

// See https://github.com/claudiajs/claudia-api-builder
api.get('/query', async function (request) {
    const aiWebServer = new AIWebServerImplementation(aiWebServerConfig)
    const query = request.query.query // "Tell me about Austin's projects involving Python"
    const result = await aiWebServer.queryAI(query)
    return result
});

```