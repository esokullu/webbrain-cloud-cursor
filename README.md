# WebBrain Cloud for Cursor

**Save once. Replay in parallel.**

Import a workflow from the WebBrain browser extension into Cloud, or save the steps of a successful Cloud Act task as a named workflow. Replay it on 2–10 independent, ready cloud browsers in parallel to compare the same check across test accounts. Ask one question about all the active tabs while you work on the change.

## Install in the desktop editor

This plugin connects Cursor to the hosted MCP server at [webbrain.cloud/mcp](https://webbrain.cloud/mcp). It includes a cloud-browser skill. You need a [WebBrain Cloud account](https://webbrain.cloud/) and a ready cloud browser to run checks.

If your editor allows [local plugin imports](https://docs.grok.com/build/agents-window/plugins#test-plugins-locally), install the plugin on macOS or Linux with these commands.

```sh
mkdir -p "$HOME/.cursor/plugins/local"
git clone https://github.com/esokullu/webbrain-cloud-cursor.git "$HOME/.cursor/plugins/local/webbrain-cloud"
```

Restart the editor or use **Developer: Reload Window**. Look for WebBrain Cloud in **Customize**. If you already installed the plugin through another source, use that installation to avoid duplicate connectors.

## Set up a browser

1. In the [WebBrain Cloud dashboard](https://webbrain.cloud/), choose a ready cloud browser and open the page you want to check. Sign in to the site directly in that browser if needed.
2. Enable the WebBrain Cloud connector under Customize. Sign in to WebBrain Cloud through OAuth and review the requested permissions. The plugin includes a public client ID. You do not need a local server or API key.
3. Give the agent the browser's name and the exact check you want to make. The connector reads the active tab in that cloud browser. A local editor preview must be reachable from that browser before you can check it.

## Check a release across two roles

1. Prepare a browser named Admin and another named Viewer. Open your staging site in both.
2. “Save my successful Cloud Act run `<run_id>` as Open reports.”
3. “Show the starting page and inputs for Open reports. Wait for my confirmation before replaying it in Admin and Viewer.”
4. “Once both runs finish, check whether each page shows an Export button. Leave both pages unchanged.”

The original browser must still have the task trace. To save a workflow, grant `webbrain.read` and `webbrain.workflows.write`. Reconnect if your existing authorization lacks the new permission. Questions and replays use `webbrain.read` and `webbrain.run`.

Supply separate inputs when the workflow needs different values for each role. If the page has changed, WebBrain may use model-guided recovery. Check the result for each browser, including any that could not start. Never retry the whole group automatically.

## Controls and privacy

Runs use your Cloud account resources. Websites can receive actions and values, and the browser's model provider may process page content. Keep credentials, secrets, private code and sensitive records out of tasks. A workflow can change website data. Cancellation cannot undo prior actions or stop hosting. Revoke access from [Connected apps](https://webbrain.cloud/oauth/connections). See [setup and support](https://webbrain.cloud/plugin/support), [privacy](https://webbrain.cloud/plugin/privacy) and [terms](https://webbrain.cloud/plugin/terms).

## License

The plugin configuration, skill and documentation in this repository are available under the [MIT License](LICENSE). The license excludes the WebBrain logo, trademarks and hosted platform. Use of the hosted service is subject to the [WebBrain Cloud terms](https://webbrain.cloud/plugin/terms).
