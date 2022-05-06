<!DOCTYPE html>
<html>
    <head>
        <title>OEP Tool finish calculation notification for {{ message.bus_date }} </title>
        <meta name="viewport" content="width=device-width, initial-scale=1.0">
        <style type="text/css">
            body
            {
                font: 10pt Calibri, Helvetica, Verdana, Arial, sans-serif;
            }
            h1
            {
                padding-left: 10pt;
                background-color: #288d47;
                color: #ffffff;
            }
            h2
            {
                padding-top: 10pt;
                padding-left: 10pt;
                color: #278e47;
            }
            div.inline
            {
                display: inline-block;
                margin-right: 50px;
            }
            div.note
            {
                padding-top: 30pt;
                padding-left: 10pt;
                color: #a3a3a3;
                font-weight: normal;
            }
            table
            {
                border-spacing: 0;
            }
            tr.line td
            {
                border-top: 1px solid #1c7825;
            }
            th.name
            {
                width: 250px;
            }
            th.timestamp
            {
                width: 140px;
            }
            td
            {
                text-align: center;
                padding-left: 10pt;
                padding-right: 10pt;
            }
            td.name
            {
                text-align: left;
            }
            td.figure
            {
                text-align: right;
            }
        </style>
    </head>
    <body>
        <h1>OEP Tool finish calculation notification COB {{ message.bus_date }} </h1>
        <div class="note">Generated on <span class="highlight">{{ message.generated_on }}</span>
            at <span class="highlight">{{ message.generated_at }}</span></div>

        <h2>Details</h2>

        <div class="inline">
             <table>
                <tr class="line">
                    <td class="name">Start</td>
                    <td class="name">{{message.start_time|timestamp}}</td>
                </tr>
                <tr class="line">
                    <td class="name">Calculation type</td>
                    <td class="name">{{message.calculation_type}}</td>
                </tr>
                <tr class="line">
                    <td class="name">Finish</td>
                    <td class="name">{{message.finish_time|timestamp}}</td>
                </tr>
            </table>
        </div>

        <h2>Files</h2>

        <div class="inline">
            <table>
                <tr>
                    <th class="name">File</th>
                    <th class="name">Path</th>
                </tr>
                {% for item in message.output_files %}
                <tr class="line">
                    <td class="name">{{item["file_type"]}}</td>
                    <td class="name"><a href="file://{{ item["file_path"] }}">{{item["file_path"]}}</a></td>
                </tr>
                {% endfor %}
            </table>
        </div>

        <div class="note">Run Id: {{ message.run_id }}</div>

    </body>
</html>