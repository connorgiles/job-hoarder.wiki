# Basic API

```ts
interface Client {
    getJobs(): Job[];
    getJob(id: string): Job;
}
```

# Boards

## Lever

```ts
import { Lever } from 'job-hoarder';

const client = new Lever('namegoeshere');
```

## Greenhouse

```ts
import { Greenhouse } from 'job-hoarder';

const client = new Greenhouse('namegoeshere');
```

## Workable
```ts
import { Workable } from 'job-hoarder';

const client = new Workable('namegoeshere');
```