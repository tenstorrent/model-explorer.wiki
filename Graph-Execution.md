If the graph has no errors, a button will be available to execute the graph, that sends the `execute` command to the server.

![image](https://github.com/user-attachments/assets/76110584-634b-4e72-ba68-ad34baedf48f)

## Request

The UI will then send graph information to the server so it can compile and run the graph again. Here are the types for the request:
```typescript
export declare interface AdapterExecuteCommand extends ExtensionCommand {
  cmdId: 'execute';
  modelPath: string;
  settings: Record<string, any>;
  deleteAfterConversion: boolean;
}
```

So far, the `settings` property doesn't have any defined information to send. This can be extended later.

## Response

The server response should follow the type below:
```typescript
export declare interface AdapterExecuteResponse extends ExecutionCommand {
  error?: string;
  log_file: string;
  stdout: string;
  perf_data?: NodeDataProviderData
}
```

In case the `error` property is present, the UI will show an error popup to the user displaying what errors occured.

<img width="401" alt="image" src="https://github.com/user-attachments/assets/8bf8d41e-555d-4bd2-94a6-27cee804555e">


If the `perf_data` property is present, if should follow the [Cusom User Data](https://github.com/google-ai-edge/model-explorer/wiki/2.-User-Guide#custom-node-data) format from Google's documentation. This will auto apply to the graph.

<img width="1269" alt="image" src="https://github.com/user-attachments/assets/446e3d1b-5a87-4a6b-885b-618e71a72eb8">
