# ⚙️ Configuration of WorldDynamics Engine

Proper configuration is key to getting the most out of WorldDynamics Engine. This page guides you through the various configuration options available, helping you tailor the plugin to your server's needs.

## Accessing the Configuration File

After the initial installation, WorldDynamics Engine generates a `config.yml` file in the `plugins/WorldDynamicsEngine` directory of your server. To modify the plugin's settings:

1. Stop your Minecraft server.
2. Navigate to the `plugins/WorldDynamicsEngine` folder.
3. Open `config.yml` in a text editor.

## Configuration Options

Here are some of the primary configuration options available:

### General Settings

- `locale`: Set the language for plugin messages.
- `update-checker`: Enable or disable update notifications.

### Government Settings

- `government.enabled`: Enable or disable government features.
  - `types`: List of available government types.
  - `default-type`: Default government type for new governments. **(💡)**

### Organization Settings

- `organizations.enabled`: Enable or disable organization functionalities.
  - `max-members`: Maximum members allowed in an organization. **(💡)**
  - `creation-cost`: Cost to create a new organization. **(💡)**

### Army Settings

- `army.enabled`: Enable or disable army features.
  - `recruitment-cost`: Cost to recruit a new army member. **(💡)**
  - `maintenance-interval`: Interval for army maintenance tasks. **(💡)**

 **(💡)** Denotes a configuration which isn't in the public build, and only in development builds, but are coming soon.

## Advanced Configuration

### Customizing Government Types

You can add or remove government types in the `government.types` section:

```yaml
government:
  enabled: true
  types:
    - DEMOCRACY
    - MONARCHY
    - DICTATORSHIP
    # Add more types as needed
```

### Setting Up Economic Integration

Ensure your server's economy plugin is compatible with Vault for seamless integration. Set economic parameters like organization creation costs under their respective sections.

## Saving and Reloading Configurations

After making changes:

1. Save the `config.yml` file.
2. Start your server, or use `/wde reload` in-game to apply changes without restarting.  **(❌)**

**(❌)** Denotes a legacy feature which has been removed.

## Troubleshooting

If you encounter issues after modifying the configuration:

- Check for syntax errors in `config.yml`.
- Ask the community or create an issue.

---

With these configurations, you can fine-tune WorldDynamics Engine to fit perfectly into the unique ecosystem of your Minecraft server. Happy configuring!
