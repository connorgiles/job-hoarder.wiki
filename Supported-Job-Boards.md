# Supported Job Boards

## Basic API

```ts
interface Client {
    getJobs(): Job[];
    getJob(id: string): Job;
}
```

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
