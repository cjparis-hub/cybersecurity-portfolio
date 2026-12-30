# Data Leak Report

Caleb Paris \| Google Cybersecurity Certificate scenario lab

## Incident Summary

A sales manager shared access to a folder of internal-only documents with their team during a meeting. The folder contained files associated with a new product that has not been publicly announced. It also included customer analytics and promotional materials. After the meeting, the manager did not revoke access to the internal folder, but warned the team to wait for approval before sharing the promotional materials with others.

During a video call with a business partner, a member of the sales team forgot the warning from their manager. The sales representative intended to share a link to the promotional materials so that the business partner could circulate the materials to their customers. However, the sales representative accidentally shared a link to the internal folder instead. Later, the business partner posted the link on their company's social media page assuming that it was the promotional materials.

## Control: Least Privilege (NIST SP 800-53: AC-6)

It addresses the POLP meaning that someone should only have access to the minimum amount of data needed to complete a task.

## Issues

Some factors that led to the leak include: having promotional material in the same folder as other information, not revoking access, lack of communication.

## Recommendations

I would say that the company should revoke access to the folder until it is needed to complete the task. Additionally, only give employees the folder that is needed.

## Justification

It'll prevent allowing an employee to send data without permission and make sure that the data being sent is correct.
