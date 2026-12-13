# PID Piper privacy notice

Updated 8 December 2026. This notice describes the current source changes. Older
installed releases can behave differently until updated. PID Piper is a desktop
and tablet app for analysing Betaflight and INAV Blackbox flight logs. The app is
operated by ishumilin. Privacy enquiries: pid-piper@shumil.in.

## Local files and settings

The app decodes and analyses the files you choose on your device. The decoder
does not upload those files or download an external decoder. Exports and the
mobile share sheet are user-initiated. A destination you select can have its own
storage or synchronisation policy. Local settings include language, update
channel, an installation UUID and cached entitlement responses. Removing the app
may leave its settings or exported files behind; delete them separately if needed.

Desktop builds keep local support logs in the application's settings directory,
under `logs/`. Records contain time, severity, fixed diagnostic categories, app
version/update channel where relevant, and random error reference IDs. They omit
flight data, filenames, complete paths, installation IDs, URLs, credentials,
raw error messages and stacks. These files are not automatically uploaded.
There are at most five files of 1 MiB each. Files expire seven days after creation
or earlier when rotated. Expired files are removed on startup, on writes and
hourly while the app runs; an app that is not running cannot delete them.
Close the app and delete the `logs` directory to remove them sooner. Operating
system backups and console capture have their own retention settings.

## Optional usage analytics

Production builds can be configured to send usage events to PostHog's EU ingest
service. Missing configuration, desktop development, mobile diagnostic builds
and screenshot capture disable this integration. The app does not create person
profiles or identify analytics with the installation UUID. A random in-memory
analytics identifier lasts for the current app launch rather than following a
named person across launches.

The app can send these events and fields:

- App opened, with app version, broad platform and desktop/mobile surface.
- Log opened, with an allowed extension category and the firmware family
  (Betaflight or INAV) when the log identifies it. Versions before 1.2.4 send
  the decoder chosen in the app instead.
- Import started, cancelled or failed, without filenames or error details.
- First non-empty analysis result per imported log, and whether the first result
  in this launch appeared within five minutes. No per-log identifier is sent.
- Successful decoding, with the same firmware family or decoder value when
  present and a sample-count band: zero, 1–9999, 10000–99999, 100000–999999 or
  at least one million.
- A chart or CSV exported, with its fixed format/type.
- A view changed, with one of the app's fixed analysis-view names.

Each event includes its occurrence time, source build revision, production
environment, schema version and whether it is a user or system action. The
service records when it receives an event. Unknown properties are discarded, including SDK
URL, page-title and referrer fields. Raw firmware headers, filenames, directories,
log samples, GPS positions, typed text and exact sample counts are not analytics
fields. Autocapture, page views, session recording, performance capture and
PostHog exception capture are disabled. IP-based enrichment is disabled in the
submitted event. The service must nevertheless receive a network address to
handle a connection; this is not a promise that no IP address reaches network
or service infrastructure. See <https://posthog.com/privacy>.

## Optional error reporting

When configured, production builds can send minimised JavaScript error reports
to Sentry's EU ingest service. The application filter keeps an error class,
application module basename and line/column positions, with event ID, time,
release and severity where available. It withholds free-form error messages,
source-code lines, complete paths, request URLs/headers/bodies, user identity,
extra contexts and breadcrumbs. No installation identity is attached. Performance
tracing, native minidumps, screenshots and native mobile crash reporting are
disabled because those attachments cannot be covered by the JavaScript filter.
This limits diagnostic detail. See <https://sentry.io/privacy/>.

These filters do not retroactively remove data sent by older releases. Previously
created PostHog person profiles and previous Sentry events require a separate
provider retention/deletion review. That cleanup has not been performed by this
source change. Provider retention settings and the absence of historical data
must not be inferred from a passing build.

## Entitlements and updates

Direct desktop licence checks send the installation UUID and explicit renewal
choice to the entitlement service. The current request can also include app
version and distribution information. The service stores licence tier, enabled
features and issuance/expiry/renewal timestamps under that UUID and returns a
signed response cached on the device for offline use. A UUID is pseudonymous,
not anonymous. Entitlement records do not currently have automatic deletion.
Contact the operator to arrange a record enquiry or deletion without posting
identifiers or flight logs in a public issue.

Abuse prevention uses short-window hashes of the connection's trusted source IP
and installation UUID in a separate environment-specific counter table. These
hashes are pseudonymous and may be linkable to an address. Counters are logically
expired after their minute window and marked for asynchronous database deletion.
Cloud expiry is not an immediate physical-erasure guarantee. Application failure
logs contain a generated correlation ID and a fixed processing-stage label, not
request bodies, addresses, installation UUIDs or raw provider error text. Hosting
providers can separately process network/operational logs; deployed retention
has not been independently verified in this change.

Self-distributed update checks contact the configured release service. Store
versions use their platform's update service. Those providers receive ordinary
connection and download information. Store purchase/download handling is subject
to Apple's, Google's or Microsoft's notices.

All distributed variants also request a public signed app-version policy. This
request contains no installation UUID, flight data, credentials or user-specific
query. The host still receives connection metadata such as an IP address. Signed
policy responses and revision/time counters are cached locally to enforce version
revocations and bounded offline operation. This policy is independent of licence
checks and may require an update before the app can be used. See
[the public privacy notice](https://www.pid-piper.shumil.in/privacy-policy) for
the current public disclosure. Operational configuration is managed separately.

## Choices and enquiries

A build without telemetry configuration makes no analytics/error-reporting calls.
There is currently no in-app telemetry preference. Blocking the configured
telemetry hosts is another device-level option, but can also disable error
reporting. This proprietary application does not promise public access to its
source code. For questions about records or privacy rights, contact the address
above. Do not include flight logs, identifiers or other private information in a
public GitHub issue. No fixed provider retention or legal compliance certification
is claimed by this notice.
